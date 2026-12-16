# The Rapid Analysis Framework and (its relationship to) RubinTV

```{abstract}
Rapid Analysis (RA) is a realtime processing framework which runs as a set of Kubernetes pods at the summit, the base test stand and USDF, turning raw exposures and telemetry into images, plots, metrics and metadata during observing.
RubinTV is a separate web application, which displays much of that output.
The two grew up together, and are often confused.
This technote describes the design of RA, the reasons for it, and how it works: how work is distributed and coordinated using Redis, how full focal plane and wavefront processing are run, including their visit-level steps, and the many miscellaneous services which run alongside them.
It then describes the RubinTV web app, in enough detail to make it clear what each system does, and where one ends and the other begins.
```

## Preamble

> This technote is a work-in-progress, because it is documenting a moving target.
> It was first written in early 2024 for a design review, and has been brought up to date since, most recently documenting the state of the code in December 2026.

> There are many ways to skin a cat.
> Many of the approaches taken here are pragmatic, and/or are the result of the particular set of constraints the system lives within, usually to do with either minimizing latency, or dealing with summit compute limitations.

## Introduction

Historically, there has been confusion about what Rapid Analysis is, what RubinTV is, and what the relationship and boundaries are between the two.
This is because they were developed at the same time, co-evolving with one another.
However, they are entirely separate, and almost totally decoupled, in the technical sense.
Therefore, we begin with definitions of each, paying careful attention to say exactly what each is, and is not.
This technote provides a detailed description of, and motivation for, the Rapid Analysis Framework, but does not go into depth about the workings of RubinTV - that is covered in enough depth to make it clear what it is and where the boundaries are, but no more than is necessary.
It is also worth noting that some of this confusion came from some poor naming choices made as the co-evolution of Rapid Analysis and RubinTV was ongoing, most of which have now been rectified, with the main item remaining to be fixed being that the RA framework still lives in a repo called `rubintv_production`[^package_renaming].

[^package_renaming]: This still hasn't happened.
    The rename touches the repo, the python namespace, the image names and the deployments at every site, all of which have to change in lockstep, and there hasn't yet been a quiet enough window to do that without risking the summit.
    It remains on the backlog.

### What Rapid Analysis is/isn't

Rapid Analysis (RA) is a realtime processing framework.
Its customers include commissioning scientists, observers, Telescope & Site personnel including AOS, science pipelines folk (particularly during early commissioning), and anyone wanting to see what's happening on the summit in realtime and/or have a general situational awareness of what's happening on the summit and how the data-taking is going.
It is a set of Kubernetes pods and a work distribution system which runs in various locations, processing data in realtime.
Currently, these locations are:
* On the summit
* On the BTS (for bi-directional testing)
* At USDF, where it processes LSSTCam data from the embargo repo (see [where RA runs](#where-rapid-analysis-runs))
* On the TTS, though this deployment has been frozen since October 2024 (see [where RA runs](#where-rapid-analysis-runs))

where "bi-directional testing" means that BTS functions as a place to test RA itself, and that RA is deployed there in order to process the test stand data as it is acquired, _i.e._ to support the other testing work that is happening on BTS.

RA is deployed via Phalanx, as the [`rapid-analysis` application](https://github.com/lsst-sqre/phalanx/tree/main/applications/rapid-analysis).
The per-site values files define which pods run at each location, how many replicas of each there are, and their memory/CPU allocations.
It was originally administered via ArgoCD from `argocd-csc`, and moved to Phalanx in October 2024.

Rapid Analysis has several outputs:
* it `butler.put()`s its outputs to the relevant local repo
* it writes per-exposure, per-visit and per-detector statistics and metrics to the Consolidated Database (ConsDB).
  This is done on the summit and the test stands, but not at USDF, where ConsDB is not writable
* it sends files to local and remote S3 storage so that data can be displayed on RubinTV (see [the history of RubinTV](#the-history-and-boundary-of-rubintv) for the data flow diagram)
* the metric bundles written by some pipeline tasks are published to Sasquatch, and thus to Chronograf, by the `butler.put()` itself, via a datastore which forwards them as they are written
* a small amount goes out over Redis, most importantly a per-visit count of the Zernike tables for MTAOS to expect (MTAOS reads the AOS results itself from the butler) (see [AOS processing](#aos-processing))
* the all sky camera's latest still and movie are uploaded to a GCS bucket for EPO

What it is not/does not have:
* it has no frontend
* it does no display of anything
    * Its health and processing status are published to Redis for realtime display via RubinTV, and every pod reports its exceptions to Sentry.


Because it does render pngs and writes them to an S3 bucket of which RubinTV is a consumer, the package is still called `rubintv_production`, and is still due to be renamed to `rapid_analysis`.

A principle of RA is to process things as quickly as possible, and when it is unable to keep up (for whatever reason), to prioritize the most recent image for a given data stream, _i.e._ to prioritize staying present over processing everything in the order it was taken.
Every queue in RA is last-in-first-out, so the newest image is always picked up first, and any backlog waits until there is spare capacity, but no guarantees are made with respect to the completeness of processing at any given point in time[^falling_behind] (see [Catchup](#catchup)), except for the AOS pipelines, which always process everything without falling behind.

[^falling_behind]: It is possible to guarantee processing all images eventually, or to guarantee always processing the most recent image, but with finite compute resources it is fundamentally not possible to guarantee both, and so a decision must be made about which to prioritize in principle.

### What RubinTV is/isn't

RubinTV is a python web app deployed via Phalanx.
It is decoupled from Rapid Analysis in the sense that the two share no code and make no direct calls to one another: the bulk _data_ flow is one-way, from RA to RubinTV, via S3.
There is a control and status channel over Redis (RA publishes the status of the cluster, and RubinTV's admin and cluster-status pages write control commands back to RA), which is described in the section on [the boundary between RA and RubinTV](#the-boundary-between-ra-and-rubintv).
Virtually all of what RubinTV shows is processed and uploaded by RA.
However, the DREAM extinction maps are written to the same buckets by a different producer, and RA then forwards them to USDF, and RubinTV now also has an observing guide whose data never touches RA at all, which it builds by querying ConsDB itself[^rubintv_queries].

[^rubintv_queries]: This means RubinTV is no longer strictly scraping-only, as it was in 2024.
    It still doesn't write data anywhere, other than its own cache and RA's Redis for control.

The RubinTV web app has been officially adopted by T&S, and is deployed via Phalanx, which was necessary for authentication, in order to be embargo-compliant.
The current version, v3, is a ground-up rebuild, and [lives here](https://github.com/lsst-ts/rubintv-v3).
At the time of writing, the cutover from v2 (which [lives here](https://github.com/lsst-ts/rubintv/)) is in progress: v3 is running on the test stands, USDF's dev instance and the dev deployment on the summit, while the summit and USDF's production instances are still on v2.
This section describes v3, as this will soon be the only version deployed.

The summit and USDF each have a dev and a prod instance of RubinTV, and the test stands always run the dev build.

What RubinTV is not:
* RubinTV does no processing of anything (the closest it gets is making thumbnails of the images it serves, and grouping ConsDB exposures into observing blocks for the guide)
* It doesn't read from the butler, nor from the EFD

#### How RubinTV works

The details of RubinTV's implementation are out of scope here, but a sketch is still useful for understanding the architectural boundaries.
RubinTV is a single-replica `FastAPI` application with a React frontend.
It never writes to S3: it only reads what RA (or another producer) has put there, and it finds it by polling.
Each location is polled by its own set of loops, so that a slow or unreachable bucket only affects that location's pages.
The current day is listed about once a second, so that each night's data shows up live during observing, and the previous day is re-listed every two minutes, to pick up anything which lands after the dayObs rolls over (_e.g._ final movies, late analyses, rewritten metadata, performance analysis of the previous night's processing, _etc._).
Older dates are swept in the background, most recent first, with the full sweep repeated every 12 hours.
A listing is authoritative for the dates it covers, so anything deleted from S3 drops out of RubinTV too.

The browser fetches data over REST, and holds a WebSocket open over which the server sends short notices that something has changed, at which point the browser re-fetches what it needs.
Images and movies are proxied through RubinTV, so the browser never talks to S3 directly.

Besides S3, RubinTV talks to RA's Redis, to read the cluster status and write control commands (see [the boundary](#the-boundary-between-ra-and-rubintv)), to ConsDB for the observing guide, and to Jira and Zephyr to name the observing blocks shown in the guide.

(the-history-and-boundary-of-rubintv)=
#### The history (and thus the shape) of RubinTV

Simon Krughoff helped us put together the initial web app, and thus it was born in the SQuaRE org, and used `saphir`.
When it needed to move beyond a web 1.0 hand-crafted html design, I employed Guy Whittaker as a web dev so that I didn't have to learn how to make websites.
This initial version was deployed on Roundtable, and stored all its data in GCS.
The summit data lived in the `rubintv_data` GCS bucket, with `rubintv_data_tts` and `rubintv_data_usdf` existing to store data from TTS and USDF respectively.
All these were served from a single frontend, which had various locations selectable from the front page, which then told the app which bucket's data to display.

When it became clear that RubinTV was going to live long term, and that its contents would be subject to embargo compliance, v2 was written, which brought about several changes.
Firstly, it moved from Roundtable deployment to phalanx.
It changed frameworks from `saphir` to `FastAPI`, and moved from GCS storage to being S3 backed, so that we could self-host the data to be embargo-compliant.
This move to S3, plus the need to have the summit display be resilient to network outages, necessitated a change in how the web app is deployed and backed, which v3 has kept.
There is one S3 bucket per (non-USDF) location, and each location's web app hosts the data from its own location, _i.e._ the summit instance shows the real summit data, the TTS deployment only shows emulated data from the TTS, and likewise the BTS shows only emulated BTS data.
The USDF-hosted web app breaks the pattern, by being the superset of all locations.
There are four S3 buckets at USDF: three which hold copies of the other locations' buckets (summit, TTS and BTS), and a local bucket for USDF's own processing (originally the full camera cleanroom testing and TS8 data, and now the processing described [below](#where-rapid-analysis-runs)).
The USDF web apps therefore still have a selectable location, whereas the per-location sites do not, as they only have access to their local data.

The copies at USDF are not replicated buckets.
RA writes every object twice: once to the local bucket, and once, from a background thread, to the corresponding bucket at USDF (the summit's goes to USDF's embargo S3).
The second write is best-effort, so it can miss objects, and the daily bucket sync described under [Miscellaneous services](#miscellaneous-services) is what brings the USDF copies back into line over time.

v3 came about because v2 had problems which were hard to fix in place.
Its cache of S3 listings grew without bound until the pod ran out of memory after a few days, its frontend was a set of separate bundles mounted into server-rendered templates, its WebSocket protocol was untyped and unauthenticated, and losing Redis degraded it silently.
v3 fixed each of these, but kept the buckets, the key conventions and the Redis keys, so that nothing had to change on the RA side.

![Diagram of data flow from Rapid Analysis to the various S3 and RubinTV instances](./images/exported/RubinTV_buckets.png)

(where-rapid-analysis-runs)=
#### Where Rapid Analysis runs

When this note was first written, the intention was for RA to be deployed, once we hit steady-state operations:

* On the summit, to process the real data
* On TTS and BTS, to process their simulated data streams, which has two purposes:
    * To have a place to test the RA framework/deployments before deploying on the summit
    * To support data taking/simulation on the test stand itself
* At USDF, to process TS8 data _only_, at the request of the camera team

with no intention of keeping RA running at USDF to process on-sky or summit data once the camera shipped.

RA is deployed at BTS, where every change is tested before going to the summit.
The TTS deployment still exists, but has been left on an image from October 2024.
TS8 processing was removed in November 2024, and RA at USDF instead now processes LSSTCam data from the embargo rack, running the `nightly-validation` pipeline from `drp_pipe` into its own collections, the results of which show up in USDF's RubinTV in its own location, as "Nightly Validation".
That deployment runs from its own branch, looked after by Colin Slater, not from `main`, and it doesn't write to ConsDB or process LATISS images.

(the-boundary-between-ra-and-rubintv)=
### The boundary between RA and RubinTV

This is what has historically caused the confusion, so it is worth stating the boundary in one place.
RA and RubinTV share no code, and make no direct calls to one another.
They are coupled by conventions rather than interfaces, in two places.

1. S3:
    * RA writes plots, images, movies and metadata into S3 under the following key convention: `{camera}/{dayObs}/{channel}/{seqNum}/{filename}` for per-image items (with `dayObs` written as `YYYY-MM-DD`, and `seqNum` zero-padded to six digits).
    * For once-per-day items, such as movies, `final` is written in place of the `seqNum`.
    * Each page which contains a per-day table has `{camera}/{dayObs}/metadata.json` written for the data, and the night reports are written under `{camera}/{dayObs}/night_report/`.
    * RubinTV finds everything it displays by listing and parsing these keys.
    * RubinTV only lists the cameras which its config file (`models_data.yaml`) marks as being present in that location, and only displays the channels and metadata columns which the file names, so a new channel from RA needs a matching change to RubinTV's config before it will appear.
        * This is by design, to allow the (non pub/sub enabled) buckets to be scraped in a sufficiently quick manner.
    * The content of the files is part of the convention too: the metadata column names, the keys used to color table cells, and the format of the night report's text.

2. Redis:
    * RubinTV connects to the same Redis instance RA uses for its work queues.
    * RA's `ClusterManager` publishes the state of every worker to a set of Redis streams, which RubinTV reads to draw its cluster-status display.
    * RubinTV's admin and cluster-status pages write control commands into keys prefixed `RUBINTV_CONTROL_`, which RA consumes (to select the AOS processing pipeline and focal plane patterns, to perform head node and worker-set restarts, to switch the witness detector, and so on).
    * These settings (the AOS pipelines, focal plane pattern and witness detector) are acknowledged by RA writing the value it applied to a matching `_READBACK` key, which RubinTV displays next to the controls.
    * RubinTV also turns on keyspace notifications on the server, so that it hears about read-back changes immediately.

Beyond these two couplings, the systems are independent: they don't share a database, call one another's APIs, import one another's code, nor do they share a deployment.
Note also that Redis is per deployment while S3 buckets are per location, which matters only at USDF: the USDF RubinTV shows all four locations' data, but its cluster-status and admin pages show, and control, only the RA deployment at USDF.

### What are `summit_utils` and `summit_extras`?

A quick note here about the packages, why they live in [the `lsst-so` GitHub org](https://github.com/lsst-so/) (which was called `lsst-sitcom` until early 2026) and not in the `lsst_distrib` metapackage, but instead in `lsst_sitcom`.

These packages break telescope agnosticism, and thus are not allowed in the core DM/Science Pipelines codebase.
I initially pushed to have them included in Science Pipelines, but understood the point that this code simply does not belong there.
It also contains code which people don't like/object to (often because it's not pipeline-like), but which needs to exist, regardless.
It also contains a lot of syntactic sugar/one-line-makers, to make things easier for summit/commissioning folk (who are not (pipeline) developers).

In `summit_utils`, the test coverage is excellent, and nothing should be added there without adding test coverage.
These tests are run in Jenkins, either as unit tests (where possible), or via the `ci_summit` package when unit testing isn't possible.
`ci_summit` runs as part of the nightly build, as well as being available on request.
The unit tests, along with `mypy`, also run on every PR via GitHub Actions, which reports coverage to Codecov.
In some sense, bugs and breakages here should be considered worse than in Science Pipelines (if such a thing is even permissible to say!), and code should therefore be as, or even _more_, carefully tested.
This is because problems here can directly result in a loss of telescope time or observing efficiency, as code in here is relied upon by closed-loop T&S operational code.

The `summit_extras` package, however, is not like this.
It is a place for adding useful code which should live in one place (for all the obvious reasons - passing functions around notebooks is Very Bad, I'm sure we can all agree) but which should explicitly not be relied upon for anything important, operational or scientific[^summit_extras_considered_harmful?].
RA does import from it, but only for plotting (the PSF, FWHM and Zernike-predicted FWHM plots, and the exposure timing plot).
RA builds both packages into its image from pinned refs, and doesn't use the stack's copies, so that what runs on the summit is fixed by RA's own Dockerfile.

[^summit_extras_considered_harmful?]: I am certain that some people would argue that the set of code which falls into this category _should be_ empty, because it either should be well-designed and tested and work for all use-cases, or it shouldn't exist.
    I am, however, not one of those people.

(why-rapid-analysis)=
## Why Rapid Analysis `!=` Prompt Processing Framework `!=` OCPS

> Soapbox section: First and foremost, Rapid Analysis is a pragmatic, "let's say yes/make things happen" area.
> That's an odd thing to say though, so why am I saying it?
> There were a large number of brilliant, hardworking scientists working on the summit/elsewhere to commission the system, and many of them were frequently blocked by needing various things to exist which simply hadn't been planned (at least with respect to data processing and software support), and which, had we stopped to do things the way we'd all like them to be done, would have resulted in significant (read: multiple months) of critical path delays.
> The point here is that this is real, important stuff, and while saying "we should have done it like X" is definitely a valid point, it needs to price in questions like "would you still say that if someone said it was a critical path activity and doing it that way would delay the activity by ~2 months?".

The overwhelming majority of Rapid Analysis pods are for processing the full focal plane data, via Single Frame Measurement (SFM) and wavefront processing: the summit runs 410 per-detector SFM workers and 32 AOS workers, alongside around 120 other pods.
In 2024, counting by either pod-type or by code line-count, the vast majority of Rapid Analysis' deployed services were "snowflake services": realtime processing services for things which had been written from scratch to support a specific non-SFM use-case, but that is no longer the case.
Most of the LATISS snowflakes have since been brought into the head node framework as [one-off processors](#one-off-processing), and of the snowflakes which remain, only the all sky and TMA services are currently deployed.


The reasons that the snowflake services are not (and could never be) `pipelineTask`s still stand, and most of them also shaped how the framework itself runs pipelines:
* Some data is not ingested - in these cases RA is working on raw files or other data, _i.e._ there is no `butler` involvement.
  Examples include:
    * StarTracker data
    * All sky camera images
    * `TMAEvents`
    * DREAM images
    * EFD data analysis over the integration window corresponding to a given LSSTCam/LATISS exposure
    * More to come, I am sure...
* Some services pull telemetry from the EFD (the mount analyses, the TMA events, and the rotator positions used to rotate the AOS results, among others), and many write to ConsDB as they go.
  Nothing in RA reads from ConsDB any more, and the writes are made from a background thread, so that a slow write can never hold up processing.
* Speed considerations:
    * Starting python and executing `import lsst.*` spin-up time (~20s when last measured), which is why the workers are long-lived pods which each process many payloads, rather than a fresh process per image
    * Quantum graph generation delay.
      This used to be about 15s for a single LATISS image, with calibs making things bad even for trivial output graphs.
      The per-detector graphs are now built with the `TrivialQuantumGraphBuilder`, directly from the dataIds and without a registry query, and only the visit-level steps still use a full query
    * Calib caching in the running process (saves ~5s for a full set of calibs), which is done with `pipe_base`'s `CachingLimitedButler`.
      This holds the calibs and the camera in memory between payloads, and passes the outputs of one task to the next in memory, saving read time.
* Many things do not and cannot have a `next_visit` event as a trigger (CCS images, StarTracker/all sky data, `TMAEvents` etc)
* We need to control the behavior when we can't keep up
    * Summit compute is not elastic the way Prompt Processing's (PP's) is.
      PP expands to cope with load, whereas RA has a fixed set of pods, and has to decide what to do when acquisition outpaces processing.
      See the [Catchup](#catchup) and [Processing Control](#processing-control) sections for how this is handled.

For non-snowflake processing, _i.e._ regular full focal plane SFM type processing, it's also worth noting that the post-SFM visit-level (`step1b`) step needs special handling to enable its use as a realtime service - see the [Full Focal Plane Processing](#full-focal-plane-processing) section for details.

As shown in the comparison table, the various different processing mechanisms have different triggers, payloads, inputs, outputs and communication protocols.
Auto-ingest is the most similar to RA, and the two could be combined in some way, for example by sharing their triggering.

![Comparison of different processing frameworks, differentiating how they're triggered, what their inputs and outputs are, and how inter-process communication and workload distribution is handled.](./images/exported/framework_comparison_with_io.png)



## Rapid Analysis Services

RA's services fall into two groups.
Most of RA is the framework built around a head node per instrument: a watcher polls the relevant butler repo, and announces each new exposure via Redis, and the head node then fans the work out via Redis to a pool of workers, with the workers running pipelines on each `dataId`.
This covers the [full focal plane processing](#full-focal-plane-processing) of LSSTCam (SFM pipelines on the imaging detectors, AOS pipelines on the wavefront detectors, and custom non-`pipelineTask` code on the guiders), of LATISS (which, when taking survey images, is also "full focal plane processing", it just has a single chip), the processing of calibration images (running `cp_verify` pipelines), and the [one-off processors](#one-off-processing) which produce most of the per-image plots and table entries.
The [snowflake services](#snowflake-services) are the rest: services written from scratch for data which isn't served via the butler, which run standalone and don't go through the head node or Redis at all.

The diagram shows the high-level relationship between the various components, which the [next section](#how-work-is-distributed-and-coordinated) expands on.
A `ButlerWatcher` notices each new exposure/visit as it is ingested and puts it on a queue in Redis, from which the head node takes it and fans the work out to the workers.
Once the per-detector workers have all finished, the head node dispatches the visit-level (`step1b`) step to a separate set of workers.
The workers write their results to the butler, ConsDB and RubinTV's S3 buckets, and the `ClusterManager` publishes the state of every worker to Redis in realtime for RubinTV to display, and RubinTV's admin page writes control commands back through Redis.
![Diagram show work distribution via Redis, processing control, and data flow from Rapid Analysis to RubinTV.](./images/exported/ProcessingControl.png)

(how-work-is-distributed-and-coordinated)=
### How work is distributed and coordinated

Everything in the diagram above is coordinated through Redis, with the same handful of patterns recurring throughout.
Pods never talk to one another directly: work, status and control all pass through Redis queues and keys, and data passes through the butler, with the exception of the binned images used to make mosaics, which go via S3, and the metadata shards described under [Metadata Servers](#snowflake-services), which go via shared disk.

The pieces are:

* Watchers:
  Each instrument has a `ButlerWatcher`, which runs as its own pod and polls the instrument's repo five times a second for new exposure records.
  Whenever the newest one changes, it pushes it onto the instrument's incoming queue, and it keeps a list in Redis of what it has already announced, so that a restart doesn't re-announce old images.
* The head node:
  There is one per instrument, running a 5Hz event loop.
  It pops the newest exposure from the incoming queue, defines the visit (to ensure safety against a visit definition race), and fans the work out.
  For full focal plane processing, this means creating one `Payload` per enabled detector and pushing it onto that detector's worker queue.
  A `Payload` is a `dataId` plus the serialized pipeline graph to run, meaning the workers are generic, and the head node decides, image by image, which pipeline each detector gets (SFM for on-sky images, `cp_verify` for calibrations, the selected AOS pipeline for the wavefront sensors, and so on).
* Detector affinity:
  Per-detector worker pods are bound to one detector, with the detector number part of their Redis queue name, so a given detector's work always goes to a pod which has processed that detector before.
  This is what makes in-process calib caching worthwhile, as the cache only holds one of each type of calib.
  There can be several pods per detector (the summit runs two per detector for SFM, and four per wavefront sensor), and the head node gives each payload to the first free pod for its detector or, if none are free, queues it on the first one.
  The per-detector pods are Kubernetes `StatefulSets`, so each pod's ordinal gives its detector and its depth, while the other pods are `Deployments`, whose replicas share a single queue and scale by replica count.
* Triggers from OCS:
  OCS can also ask RA to process something, by pushing a list of visit IDs onto a named Redis list (`{instrument}-FROM-OCS_{request}`) for the relevant pod to consume.
  This is how the focus sweep analysis was run when a sweep finished, and how donut processing was launched on ComCam.
  Nothing reads these lists at present, but it's noted here as it's a significant architectural feature which could easily be re-enabled if needed.
* Last-in-first-out queues:
  Both the incoming queue and the worker queues are LIFO, so the newest image is always taken first, and older work waits underneath it.
  This is how RA stays present when it can't keep up (see [Catchup](#catchup)).
* Pod health:
  Each worker sets a short-lived "I exist" key in Redis (with a 30s TTL), refreshed every few seconds while it waits for work, and an "I'm busy" key (with a 15 minute TTL, as a safety net) while it is processing.
  This allows RA to be robust to potentially missing pods, as well as allowing monitoring of the cluster's health and processing status.
  The head node and the `ClusterManager` use these to tell free, busy and dead pods apart without talking to any pod directly, and this is the state shown on RubinTV's cluster-status page.

The trigger for the visit-level (`step1b`) step works as follows: since each detector is processed independently and in parallel, something has to know when _all_ of an exposure's detectors are finished, so that `step1b` can run.
This is done with a single per-exposure hash in Redis: at fanout time, the head node writes the set of detectors it expects to finish processing, _i.e._ which it has dispatched, and as each worker finishes, it writes back a "detector N finished" field.
Each detector has its own field, so these writes can't race one another.
On every loop, the head node compares finished against expected, and dispatches `step1b` once the set is complete.
Failed detectors are marked as both finished and failed, so that a single failed CCD doesn't hold up the focal plane.
This covers anything which Python can catch, but a pod which is killed outright (_e.g._ for running out of memory) never reports back, and as there is no timeout on the trigger, that exposure's `step1b` never runs.
The hash has a 2.5 day TTL, so these get cleaned up eventually.

At present, nothing is retried - a worker which fails on a payload reports the failure (to Redis, as above, and to Sentry assuming there are errors involved), logs it, and moves on to its next payload.
The head node catches and logs errors in its gather and mosaic dispatch and carries on, while an error in handling a new exposure or a control command takes it down, at which point Kubernetes restarts it, and the exposure it was handling at the time goes unprocessed.
This should not (and in practice never does) happen.

(snowflake-services)=
### Snowflake Services

These are the services written from scratch for data which isn't delivered by the butler.
Each runs as a standalone pod with its own watcher loop, and none of them touch either the head node or Redis.
At the time of writing, the all sky camera processing and TMA services are the only raw-data processing services deployed, as the StarTracker processes were switched off in March 2026.

All sky images
: A service (outside of RA) writes files to a fixed root path on disk at the summit, with a subdirectory per `dayObs`.
  The all sky service monitors this path for new per-night directories, and once they exist, scans for new files, and each time one lands, re-stretches the image to enhance the contrast, overlays the cardinal directions on it, overlays the time the image was taken, and sends it to S3 for display on RubinTV, as well as uploading it to the EPO GCS bucket for public display.
  Every 10 minutes, if new images have arrived, all images taken on the current day are animated, and the updated animation is sent to S3 for RubinTV display, and to the EPO bucket.
  These images are not ingested, and an obs_package does not exist for them, nor is there one planned, as far as I am aware.
  At the end of each day the final animation is sent to RubinTV's S3 for access via the all sky "historical" section for posterity, and a couple of days later, the cleanup pod (see [Miscellaneous services](#miscellaneous-services)) deletes that day's stills and intermediate movies from S3, leaving only the final movie.

StarTracker Image Processing
: For images taken by the three Star Tracker cameras (wide, narrow and fast) a `wcs` is constructed from the image headers (including fixups), source detection is run, and an astrometric solution is found via a custom interface to astrometry.net (this is a local command line solve, not an web API call).
  The offset between the fitted `wcs` and the nominal TMA pointing is calculated, and the various WCS parameters and residuals with respect to the nominal pointing are sent to RubinTV for display.
  These images are not ingested, and a working obs_package does not exist for them.[^startracker_obs_package]
  This processing has been switched off since March 2026, but the code is still there (along with its own metadata server, and a catchup service for filling gaps), so it could be switched back on with a deployment change, and RubinTV still serves the old data, under "Previously Used Channels".

[^startracker_obs_package]: If one is ever made, image retrieval and WCS creation could be done via a butler and `afwImage`, but this wouldn't really gain RA much.

TMA Event Generation
: A `TMAEventMaker` is polled every 10 seconds for the current day's events, which are generated from the EFD via the `TMAStateMachine` (see [SITCOMTN-098](https://sitcomtn-098.lsst.io/) for the technical details defining what a `TMAEvent` is, and how they're generated).
  For each new TMA movement, two plots are made from the EFD telemetry: one of the mount's motion, and one of the M1M3 hardpoint forces during the movement.
  These go to RubinTV, with summary values for each movement in the TMA page's table.
  Nothing from this service goes to ConsDB, as these don't map to exposures.

Metadata Servers
: These were originally a workaround/crude substitute for the visit/summit database, and, even now ConsDB exists, they are still how every table on RubinTV is made.
  Any running service can write a `metadataShard` to a specific directory, with the directory being determined by which instrument it relates to (and, for LSSTCam, which table it should be displayed on, as the AOS and guider pages have tables of their own).
  These `metadataShards` are `json` files which are named by the `dayObs` that the data relates to, and contain one-or-more dictionaries of data, keyed by `seqNum`, containing one or more values for that `seqNum`, _i.e._ one or more columns values for that `seqNum`-row.
  These files are collated and merged into a per-`dayObs` `json` file every 1.5 seconds by a `TimedMetadataServer`, one per table, which uploads the merged file to S3 as that day's `metadata.json` any time the file is updated.
  This allows any running service to asynchronously put one-or-more values into the table (_i.e._ enables partial row updates), with the value(s) simply updating the value(s) in the table.
  This makes partial, asynchronous, inter-process writes trivial, at the expense of having a proper database.
  A shard can also set the color of a cell, by writing an `_`-prefixed key alongside the value, and a value can carry extra detail which RubinTV shows in a popup.
  Many of the same values are also written to ConsDB, but not all of them, and the merged files are the sources of truth for the tables on RubinTV.

Night Report Generation
: This was a service which created a selection of pre-defined plots throughout the night for LATISS, remaking them all each time a new image was taken, with a small framework which makes adding new plots easy, so that summit users/commissioning folk could add plots there to appear on RubinTV.
  It hasn't been deployed since LATISS moved over to the head node framework in early 2025, so at present RA makes no night reports, but the service and its plot framework are still there, and RubinTV still serves the old reports, so they could easily be brought back, for either telescope.

The LATISS services which used to be listed here (the monitor image, the `ImageExaminer`, the `SpectrumExaminer` and the AuxTel mount torque analysis) were moved onto the head node framework in early 2025, and now run as [one-off processors](#one-off-processing).
There also used to be a separate catchup service, which found gaps in the processing for various channels and re-ran them, and which also made LATISS's end-of-day movie.
It was removed in 2026, as LATISS's processing now goes through the head node framework, where the queues themselves do the catching up (see [Catchup](#catchup)).
This is notable only because RubinTV still serves the LATISS movies made before then.

(full-focal-plane-processing)=
### Full Focal Plane Processing

For the sake of simplicity, this section only considers the summit, but note that similar systems are in place at the other locations, with no real architectural differences, just different `instrument`s' data streams being processed, and some differences in what is switched on (ConsDB writes and the cleanup only happen on the summit and the test stands, BTS only processes a sparse pattern of detectors by default due to compute constraints, and USDF runs a different pipeline, as described [above](#where-rapid-analysis-runs)).

It is worth noting that the fact that RA needs visit-level (`step1b`) processing makes it architecturally different to Prompt Processing.
Prompt Processing, at least in terms of its _realtime_ behavior, is entirely detector parallel - the only visit-level steps are run at the end of the night, whereas in RA, full focal plane metrics need to be computed constantly as the night's observing goes, as well as generating things like full focal plane mosaic images for display in the control room.
This therefore requires its own architecture.

For each `instrument` (currently `LATISS` and `LSSTCam`, ComCam having been decommissioned), the architecture is as follows:

1) Trigger: the instrument's `ButlerWatcher` announces each new exposure as soon as its exposure record lands in the repo[^new_sfm_trigger], and the head node dispatches it to the worker nodes, as described [above](#how-work-is-distributed-and-coordinated).
   The head node doesn't wait for all of the raws to be ingested; each worker waits (for up to 20s) for its own detector's raw to appear.
2) Scatter (`step1a`): the head node, via its detector-fanout logic (`doDetectorFanout`), sends the individual detector-images to the per-detector `SingleCorePipelineRunner` worker pods for processing through the `quickLook` pipeline from `drp_pipe`, which is the normal DM Single Frame Measurement pipeline[^SFM_caveat], in a scatter-type step.
   The per-detector work this fanout creates is what the pipelines code calls `step1a`.
   The fanout itself always uses detector affinity.
   Work only reaches detector-agnostic workers (the backlog workers) when the `ClusterManager` moves it there (see [Catchup](#catchup)).
3) Visit-level processing (`step1b`): as each per-detector worker finishes its `step1a`, it marks itself as finished in Redis, and as soon as every expected detector for an exposure has done so, the head node dispatches a visit-level `step1b` payload to a dedicated visit-level worker.
   For LSSTCam, `step1b` consolidates the per-detector summaries into the visit summary (`preliminary_visit_summary`), which is where the visit-level metrics come from.
   The PSF and FWHM plots made from it are made afterward, by separate plotter pods, which the `step1b` worker dispatches itself when it finishes.

It should be noted that this process runs in parallel for both the imaging chips and the wavefront sensors, with care being taken to always dispatch AOS `step1b` quanta to the pipeline matching their `step1a` dispatch, as these are switched asynchronously during the night.

[^new_sfm_trigger]: It would be very easy to change the trigger for SFM to use the same mechanism as the auto-ingest framework and/or integrate the two frameworks' triggering, to save polling the butler, but it should be noted that only applies to SFM-type and other raw-image processing.
    Both are already using Redis for work distribution.

[^SFM_caveat]: The shape of the pipeline, and the processing code itself, is the same as for command-line SFM, _i.e._ when it is run with `pipetask run`, but it is not run through the command line architecture, nor with a `SimplePipelineExecutor` or `SeparablePipelineExecutor`.
    Instead, each worker builds a quantum graph for its payload and runs the quanta itself, one at a time, with a `SingleQuantumExecutor`.
    This is partly for the speed reasons outlined [previously](#why-rapid-analysis), and partly because it lets the worker act after each quantum.
    As soon as ISR has finished, it writes the binned image for the mosaic and says so in Redis, so the post-ISR mosaic can be made long before the rest of the pipeline is done, and it writes each task's metadata shards and ConsDB entries as it goes.

The products which appear on the main LSSTCam page on RubinTV from full focal plane processing are:

* `witness_detector`: for on-sky images, a moderately high resolution rendering of a full detector's image (detector 94, unless another has been selected on RubinTV's admin page) from its `preliminary_visit_image`, made as soon as SFM's per-detector step has finished across the focal plane, stretched using a midtone stretch to show the sky background and faint sources as well as bright stars.
  For calibration images it is the post-ISR image of the same detector.
* `focal_plane_mosaic`: the binned post-ISR mosaic of the whole focal plane.
  Each worker writes its detector's binned post-ISR image as soon as its ISR step has finished, and the mosaic is dispatched as soon as every dispatched detector has done so, which is usually well before the rest of `step1a` is done.
* `calexp_mosaic`: the binned mosaic of the `preliminary_visit_image`s, the final output of SFM's per-detector step, dispatched at the same time as `step1b`.
  The name dates from when these were calexps, and has been kept so the objects in RubinTV's S3 didn't need migrating.
* `psf_shape_azel`: full focal plane PSF shape plot, made after `step1b`
* `fwhm_focal_plane`: full focal plane FWHM plot, made after `step1b`
* `mount`: mount tracking analysis made with data from the EFD (the LSSTCam analog of the AuxTel mount torque analysis), made by a [one-off processor](#one-off-processing) as soon as the exposure record arrives
* `event_timeline`: per-image timeline plot, showing coordination between various asynchronous but coordinated summit systems, made by the same one-off processor
* `day_movie`: a per-day movie of the night's images.
  RubinTV has a channel for this, and RA has code to make it, but it isn't currently deployed

Everything the `pipeline`s produce is `butler.put()`, including the post-ISR and visit images, while plots are sent to RubinTV's S3, and metrics to ConsDB.
The binned images used to make the mosaics are the only intermediate products which don't go through the butler, and are written to a scratch area in the S3 bucket.
The cleanup pod deletes these after two days, and prunes the butler outputs after a few weeks (see [Miscellaneous services](#miscellaneous-services)).

The outputs go into a `quickLook` collection chain per instrument (_e.g._ `LSSTCam/runs/quickLook`), and the head node starts a new run in the chain whenever it starts up with different package versions to those used for the latest run, so that every run in the chain was made with a single set of software versions.

There is also a nightly rollup worker, for processing which aggregates over a whole night's visits.
It is still deployed, but the head node doesn't currently dispatch anything to it.

![Diagram show work distribution via redis, processing control, and data flow from Rapid Analysis to RubinTV.](./images/exported/Rapid_Analysis_Framework.png)

#### Calibration images

Bias, dark and flat images go through the same fanout process, but with the `cp_verify` pipelines as the target.
The per-detector step is ISR, plus `cp_verify`'s per-detector checks, which measure per-amplifier statistics on the residual image.
The guiders and wavefront sensors aren't run through the `cp_verify` checks, as their statistics aren't comparable with the science detectors'.
However, they still run through ISR, so that the post-ISR mosaics are complete.
The visit-level step for the `cp_verify` pipelines merges the per-detector results for the exposure, and calculates the metrics.
For biases and darks, these are published to Sasquatch, while the flats only make plots.
Some of these metric tasks currently use only the `instrument` dimensions, and therefore rewrite the same dataset for each exposure, meaning two of them running in parallel would conflict.
All calibration `step1b`s are therefore sent to the same worker to ensure serial execution.
Images of all other types which don't get SFM (_e.g._ `unknown`) get ISR only.

(aos-processing)=
#### AOS (wavefront) processing

At the four corners of the LSSTCam focal plane are the wavefront sensors, one in each corner, each split into an intra- and an extra-focal half, which appear as eight detectors.
For every exposure which isn't taken as a full-array-mode (FAM) image (see below), the head node fans these eight detectors out to `AOS_WORKER` pods, separately from, and in addition to, the SFM fanout of the imaging detectors.
The per-detector step detects donuts, makes cut-outs of them, and estimates the Zernike coefficients.
Since the halves of each sensor are processed in different pods, the pod with the extra-focal detector waits (for up to a minute) for the cut-outs from its intra-focal partner to land in the repo, and the Zernikes are then measured on the four detector-pairs.
There is then an AOS visit-level (`step1b`) step, with its own pool of workers, which aggregates the per-detector Zernike tables for the exposure and makes the AOS QA plots.

In full-array mode (FAM), the _whole_ camera is deliberately pistoned from intra- to extra-focal, to take a dedicated defocused pair sampling the full focal plane, and the analysis is therefore conducted across the whole focal plane rather than in the corners.
The head node recognizes these acquisitions from their observation type, and skips the corner fanout, sending the imaging detectors in the current focal plane selection to the SFM workers, running the selected FAM pipeline in place of SFM.
Here, the two halves of a pair are separate exposures, so each detector's quantum for the extra-focal image waits (for up to five minutes) for that detector's outputs from the intra-focal image.

A few things are worth calling out, because they make AOS architecturally different from the rest of RA:

* It is _paired_, and in FAM the pair spans two exposures, so the control plane has to be careful not to switch the FAM pipeline _between_ the two images constituting a pair.
  If a control message from RubinTV arrives to change the FAM pipeline after the last image fanned out was the intra-focal half of a pair, it is rejected, and `REJECTED_BETWEEN_PAIR!` is written to its read-back key so that the observer can see it was deliberately ignored, rather than the system silently doing the wrong thing.
  The command isn't retried, so it needs sending again once the pair is complete.
  The regular corner pipeline needs no such interlock, as the pair is contained in a single exposure, and the pipeline used for each exposure is recorded in Redis for its `step1b` to read back.
* The choice of algorithm can be changed at runtime from RubinTV's admin page, which has separate menus for the corner pipeline (Danish or TIE, paired or unpaired, with various binnings and WCS refits, plus the AI donut and TARTS variants) and the FAM pipeline (Danish or TIE).
  All selections are persisted in Redis so that they survive head node restarts or RA redeployments.
* Unlike almost everything else in RA, the AOS results are not purely for human consumption.
  The `zernikes` tables written to the butler are what MTAOS (the active optics system's control loop) reads, _i.e._ they're the input to the optical state reconfiguration control loop, and when the head node dispatches an AOS `step1b` it also writes, to a Redis hash for MTAOS, how many of these tables to expect for that visit.
  The plots and Zernike pyramids still go to RubinTV for situational awareness, and the per-detector Zernikes and per-visit AOS FWHM estimates go to ConsDB.

The AOS plots made in `step1b` come from tasks in `donut_viz`, which upload them to RubinTV themselves, by importing RA's uploader.
This is the one downstream import of RA's code.
The S3 keys and bucket configs therefore come from RA, but the names of those channels are defined in `donut_viz`.

The products which appear on the LSSTCam AOS page on RubinTV are:

* `fp_pairing_plot`: post-ISR images of the corner detectors, with the intra/extra-focal donut pairings marked
* `fp_donut_gallery`: gallery of cut-out donut images
* `zk_measurement_pyramid`: the measured Zernike coefficients across the field, one panel per term
* `zk_residual_pyramid`: the same, minus the intrinsic Zernikes from the optical design
* `psf_zk_panel`: the PSF FWHM implied by each donut pair's Zernikes, per detector
* `donut_fits`: the donut cut-outs alongside their fitted models
* `zernike_predicted_fwhm`: the corner Zernikes interpolated across the field, alongside the measured and the Zernike-predicted FWHM.
  This is made by an RA plotter pod after SFM's `step1b`, from both the SFM and AOS visit-level outputs
* `dof_predicted_fwhm`: the FWHM predicted from the fitted optical state (the degrees of freedom), made by the same pod
* `focus_sweep`: results from focus-sweep observations, made when OCS asks for a completed sweep to be analyzed (see [How work is distributed and coordinated](#how-work-is-distributed-and-coordinated)).
  The analysis is still there, but nothing has been listening for these requests since October 2026 when OCS stopped sending them.

##### Blitz

The structure above has a lot of moving parts for each image: eight payloads, a wait for each pair's cut-outs to cross between pods, every intermediate product going through the butler, and then a separate `step1b` dispatch.
The blitz pipelines (`AOS_BLITZ_BIN_1` and `AOS_BLITZ_BIN_2`, unbinned and 2x binned) collapse all of this into one quantum.
It runs `ts_wep`'s `DonutBlitzCornerTask`, which goes from the raws to Zernikes for all the corner detectors at once (ISR, donut selection, cut-outs and wavefront fitting), forking the work across the cores of a dedicated multi-core `AOS_BLITZ_WORKER` pod, and writing no intermediates to the butler.
When a blitz pipeline is selected, the head node sends a single payload for the visit to the blitz workers, in place of the eight per-detector ones, and there is (currently) no `step1b`.

Blitz isn't yet the main AOS path, so it doesn't currently write the `zernikes` tables MTAOS reads, nor anything to ConsDB, and it isn't offered on RubinTV's AOS pipeline menu.
To compare its outputs and timings with the main pipelines in operation, the site config names a _shadow_ blitz pipeline, which runs alongside the selected active pipeline on every image whose corners get the AOS fanout (_i.e._ not on calibrations or FAM images, but all other images), unless the selected pipeline is itself a blitz one.
The shadow pipeline writes only its own blitz-named datasets to the butler, uploads nothing to RubinTV, and tells MTAOS nothing, so it can't collide with the selected pipeline's outputs.
The summit and BTS run the blitz shadow pipeline, and its stages appear on the AOS timing plot alongside the active pipeline's.

Activating the blitz pipeline as the main pipeline will, at present, mean the corner detectors get no post-ISR images, so they are blank in the mosaic, and the residual AOS FWHM and the predicted-FWHM plots won't be able to be made.
Because a single blitz quantum reads the calibs for every corner, the blitz workers cache the per-detector calibs for all eight corners and the per-filter ones for all six filters, where the other workers cache one of each.
This saves many seconds of i/o per image, and determines how much memory each blitz pod needs.

##### LATISS wavefront processing

LATISS's wavefront images are processed by `ts_wep`'s `LatissMonolithTask`, which handles a whole intra/extra pair in a single quantum, because the LATISS alignment exposures have (approximately) only a single bright donut in them, which the standard detection tasks aren't optimized for.
When the extra-focal image of a pair lands directly after its intra-focal partner, the head node sends one payload covering both to a LATISS AOS worker.
These are kept separate from the SFM workers so that slow image processing never holds up the wavefront pipeline.
There is no `step1b` for LATISS wavefront processing, and no pipeline selection from RubinTV.
As for LSSTCam, the results go to the butler for use in the control loop.

#### Guider processing

The remaining non-science detectors are the eight guider sensors, which are read out repeatedly through the exposure as small `Stamp`s.
For every LSSTCam exposure, the head node sends a one-off payload to a `GUIDER_WORKER`, which skips images which can't see the sky (except the daytime checkout darks), waits (for up to 30s) for the guider data to land in the butler, and then processes the whole series of stamps in one go, using the guider code in `summit_utils`, to find and track stars across the stamp-series and measure them through the exposure.
Again, as this isn't a real `pipelineTask`, there is no `step1b` here.
The guider metrics (star counts, drift, and the RMS in alt/az and rotation, the PSF FWHM and its ellipticity through the exposure, stamp counts and seeing estimates) go to ConsDB and to the guider table on RubinTV.

The guider processing produces:

* `full_movie`: a movie of the full guider stamps across the exposure
* `star_movie`: a movie of cut-outs around the tracked star through the exposure
* `centroid_alt_az`: the star's centroid motion in alt/az
* `flux_trend`: the per-star flux trend through the exposure
* `psf_trend`: the per-star PSF trend through the exposure

where the last three are only made if at least one star was tracked through the exposure.

(one-off-processing)=
#### One-off processing

Not everything the head node dispatches is a pipeline, and moreover, not everything needs a scatter/gather fanout.
A set of one-off processor pods produce many of the per-image plots and table entries on RubinTV.
These aren't per-detector: each takes the whole exposure and reads whichever single detector it needs (if any), and the head node gives each payload to a free pod of the right flavor.
They are dispatched at three stages:

* As soon as the exposure record arrives, because no pixel data is needed.
  Services like these make the mount tracking analysis from the EFD data, the `event_timeline` plot (for LSSTCam), and the table entries which only need the exposure record (the time since the previous exposure, nominal coordinates, filter, _etc._).
* Once the per-detector step has finished, using the post-ISR image.
  For LSSTCam this adds the focus position, the rotator angle, a quick PSF estimate and any exposure log annotations to the table, and, for calibration images, makes the `witness_detector` image.
  For LATISS this is where the `monitor` image, the `ImageExaminer` (`imexam`) and, for dispersed images, the `SpectrumExaminer` (`specexam`) plots are each made.
* For LSSTCam on-sky images, once SFM's per-detector step has finished everywhere, using the `preliminary_visit_image`.
  This makes the `witness_detector` image, of a detector chosen from RubinTV's admin page (the central detector, by default), and adds the pointing offsets and summary statistics to the table.

Some of these values go to ConsDB as well as to the tables on RubinTV, _e.g._ the mount tracking errors and the rotator angle.

#### LATISS

LATISS goes through the same framework as LSSTCam, just with a single detector.
On-sky images are processed with `atmospec`'s `processStar` pipeline rather than SFM: the per-detector step is ISR, and the rest of the pipeline runs as the visit-level step, as these steps require it to be on-sky.
The [one-off processors](#one-off-processing) then make the plots and table entries as discussed above.
CWFS images get ISR only, and when the extra-focal image of an intra/extra pair lands, the head node sends a single payload covering the pair of images to the dedicated LATISS AOS workers (see [AOS processing](#aos-processing)).

(processing-control)=
#### Processing control

Full focal plane processing can be configured at runtime via RubinTV's admin page, which writes control commands to Redis that the head node consumes.
Besides the AOS pipeline selection described above, this sets which detectors are processed, and the head node and each set of workers can be restarted from there too (see [Miscellaneous services](#miscellaneous-services)).


##### Focal plane selection

The head node's fanout sends work to all the detectors enabled in its current `CameraControlConfig`.
On the summit, this is nominally the whole focal plane (all 189 science detectors, plus the wavefront sensors, which are always dispatched), and it defaults back to that whenever the head node restarts.
A named pattern can be selected from RubinTV's admin page in order to reduce the load on the cluster, and the head node will fan out only to those detectors:

* `all`: every science detector
* `ccd_checkerboard`: alternating CCDs, which keeps full area coverage at about half the load
* `raft_checkerboard`: alternating rafts.
  This gives more continuity at small scales at the expense of worse spatial sampling of the focal plane
* `5-on-a-die`: five rafts, laid out like the pattern of five pips on a die
* `minimal`: the two detector-diagonals and the two cardinal lines through the center of the focal plane
* `ultra-minimal`: just the two diagonals

The code allows for arbitrary selections (single rafts, e2v-only or ITL-only, and so on), but only the named patterns can be selected from RubinTV.

![Illustration of some focal plane CCD selection patterns. Note that arbitrary selections are also possible.](./images/exported/focal_plane_patterns.png)

Two things which were planned, and which the 2024 version of this note described, don't exist.
Firstly, the selection is not dynamic: nothing looks at the acquisition rate or the queue lengths to down-select automatically, so the pattern only changes when someone changes it.
This automatic down-selection was never implemented because the cluster has virtually always been able to keep up.
Secondly, the modes in which the pattern varies with time (flipping the phase of the checkerboard on every image, or every other image, so that no detector is always skipped, or guaranteeing the full focal plane for a specific exposure) exist as options in the code, but aren't accessible, so the pattern is always constant.
Neither has been missed so far, as we are processing the full focal plane on every image, and have not (yet) had to drop to a sparser pattern in practice.


(catchup)=
##### Catchup

There is no dedicated catchup service for full focal plane processing.
When the cluster falls behind, payloads accumulate on the per-detector queues underneath the newest work, and twice a second the `ClusterManager` moves payloads from the longest SFM queues to free pods which aren't needed for new work: the backlog workers (a pool of detector-agnostic workers, currently 50 at the summit), the SFM pods of any deselected detectors, and the SFM pods numbered for the guider and wavefront detectors, which never receive fanout.
Where it can, it picks a backlog worker which last processed the same detector, to make use of its calib cache, and payloads moved to a pod which isn't a backlog worker are marked as "guests", and displayed as such on RubinTV's cluster-status page.
AOS work has its own worker sets which are sized to never saturate, and as such, AOS payloads are never moved.
Once the acquisition rate drops below the processing rate, which in practice means as soon as there is any pause in image-taking, and certainly by the end of the night, the backlogs drain.
The only work lost along the way is whatever was in progress if a pod is killed outright, as described [above](#how-work-is-distributed-and-coordinated), which should nominally never happen.

(miscellaneous-services)=
### Miscellaneous services

A handful of other pods run alongside the image and data processing pods which don't fit into either the snowflake or the full focal plane categories.
They are mostly small, and exist to keep the cluster observable and tidy.

Cluster status, rebalancing and worker resets
: The `ClusterManager` runs as its own pod (for LSSTCam only), and twice a second it does three things.

  Firstly, it reads the state of every worker pod from the existence and busy keys described in [How work is distributed and coordinated](#how-work-is-distributed-and-coordinated), along with their queue lengths, and publishes these to a set of Redis streams, one per worker set, writing only when something has changed.
  RubinTV reads these to draw its cluster-status page, which shows each pod as free, busy, queued (with its queue length), restarting, or running a guest payload.

  Secondly, it rebalances the SFM backlog, as described under [Catchup](#catchup).
  The head node knows which detectors it is processing, but not which pods exist, while the `ClusterManager` knows the reverse, so the head node publishes its list of deselected detectors to Redis for the `ClusterManager` to use when looking for spare pods.

  Thirdly, it consumes the `RUBINTV_CONTROL_RESET_*` keys set from RubinTV's cluster-status page, and sends a restart payload to every pod in the addressed worker set, which is how a worker set is restarted from the control room without redeploying anything.
  A pod which receives one of these payloads finishes its current payload, marks itself as restarting, and `exit()`s, and Kubernetes starts it again.
  The head node has its own reset key, which it consumes itself.

Performance monitoring
: RA monitors its own performance.
  Each morning, the cleanup pod (below) gives the `PerformanceMonitor` pods the previous night's LSSTCam exposures, and they pull the per-task logs to calculate the timings for each task, and, for the AOS timing plot, the readout and ingest times from the EFD, as reference points.
  From these, they make a timeline of each image's processing steps, a plot of the AOS timings, and per-task statistics (durations and failure counts), which are written as metadata shards, and which a `TimedMetadataServer` uploads to S3 for the Rapid Analysis Performance page on RubinTV.
  This lets the developers and Observing Specialists see how long each pipeline step is taking, where the bottlenecks are, and whether the cluster is keeping up.

Butler responsiveness watchdog
: `butlerCanary` is a small pod, currently only deployed at USDF, which sits in a `while True` loop calling `butler.get("raw", ...)` for each of the 189 science detectors of a recent LSSTCam exposure in turn, sleeping a minute between calls, and logging the duration of every `get`.
  It does nothing with the data and produces no plots.
  Its only purpose is to give a continuous, independent measurement of how long a butler read of a raw is currently taking at USDF.
  If butler reads start getting slow (which has happened historically, and which degrades everything downstream without raising any errors), this is the canary which announces this degradation.

Daily cleanup and bucket sync
: The cleanup pod (`TempFileCleaner`) runs on an astronomical clock, on the summit and the test stands.
  At sunrise it performs fixed daily chores: dispatching the previous night's performance monitoring payloads, deleting the large pixel products (`post_isr_image` and `preliminary_visit_image`) from the butler once they are 30 days old, deleting anything more than two days old from the plot directories on disk and from the binned-image scratch area in S3, deleting old all sky camera stills and intermediate movies from both the local and USDF buckets, and running a full S3 _bucket sync_, which lists both buckets and copies anything in the local bucket which didn't initially make it to USDF up to USDF, bringing the USDF copy back into line with the local one[^bucket_sync_caveat].
  Once the chores are done, for the rest of the day until sunset, it prunes a hand-curated list of small datasets (`isr_metadata`, `preliminary_visit_image_background`, the various binned ISR products, and so on, listed in `DATASETS_TO_CLEAN` in `cleanup.py`) from the butler once they are 14 days old.
  This pass is throttled, running in batches, and sleeping between batches for as long as each one took, so as not to overload the summit postgres.
  Both kinds of pruning only apply to LSSTCam.
  After sunset it sleeps until the next sunrise so as to never overlap with observing.

[^bucket_sync_caveat]: The remote upload that happens at the moment a plot is first written is best-effort: each upload is made from a new background thread, with no retries and short timeouts, so that if USDF is briefly unreachable (which it often is) or the upload is slow, the local copy is still written and displayed on summit-RubinTV, but USDF misses the object.
    The daily sync is what guarantees the copy at USDF catches up.


## Notes

### Development workflow

In 2024, the way changes reached the summit was by having a small, pre-selected set of `eups` managed DM packages `git pull` from a `deploy-summit` branch on pod startup.
The reason was speed: a full image rebuild took at least 30 minutes, the image pull for a new image often took another 10, and hotfixes often needed to be much much faster than either of these.
The downside was that these branches had to be kept compatible with the base image or the service would fail, and while this was not hard for experts, it did require some breadth of knowledge and care to be taken, and the number of packages being pulled grew to eleven.

Pulling at startup was retired once we started versioning things properly.
The Software Version Acceptance Board (SVAB) process, which has been introduced since this note was first written, requires that we know exactly what is running, as does basic good practice once out of early commissioning.
The pull mechanism still exists in the startup script, but the summit and the BTS have pulled nothing since May 2026 (USDF still pulls `drp_pipe`).
Changes now go out as Docker images:

* Every PR builds an image, tagged with the branch name, in GitHub Actions, which then runs `mypy` and the unit tests inside the built image.
  A warm build takes around six minutes.
* Every package the image includes is pinned in the Dockerfile to a tag or a commit, which CI checks, so the image contains the same code wherever it runs.
  The head node records the versions of any packages which determine the AOS results, and of the base stack itself, against every image it dispatches, writing them to the AOS table on RubinTV, from where they can be backfilled into ConsDB.
  Outside of CI it refuses to start if they don't match the pins.
  Pulling any of these packages at startup would therefore stop the head node from starting.
* The image is deployed to BTS first, and then to the summit, by changing the image tag in the Phalanx values files.
  Both sites always pull the image when a pod starts, so a fix can still go out without touching Phalanx, by pushing to the same branch and restarting the affected pods.


(testing)=
### Testing

RA's tests come in two parts.
The unit tests (around 600 of them at the time of writing) use `fakeredis` and `moto` in place of Redis and S3, and run as true CI in GitHub Actions on every PR, inside the built image, with coverage reported to Codecov.
The ones which need a real butler, including the tests of the pipeline graphs themselves, are skipped there, and are run by hand at USDF.
The package is fully type-annotated and checked with `mypy` in the same CI run, and a separate `mypy-coverage` workflow reports its annotation coverage on every PR, ensuring it stays at 100%.

A second, much more thorough "CI integration suite" runs a mock deployment of RA itself at USDF, with these runs triggered by hand.
Real pods run as subprocesses, against a real Redis and a real butler, and process a set of pre-selected images end to end: SFM on 18 LSSTCam detectors, a FAM pair processed in these same "pods", `cp_verify` on a bias, a dark and a flat, the AOS, blitz and shadow-blitz pipelines, and LATISS SFM and CWFS pairs.
It checks the output plots, the Redis bookkeeping, the butler outputs and the count sent to MTAOS as well as checking for failed quanta, and there is a tool for pulling any tracebacks out of the pods' logs afterward.
Because it needs real data and a butler, this suite can only be run manually at USDF, but in return, its coverage is much broader than that of either the unit tests or testing the deployment on BTS.

### Techdebt

There are a few remaining places where Rapid Analysis has some accumulated tech debt.

* `LocationConfig`: The way per-site configuration is handled could use some modernization.
  It now has its own module, unit tests, and a check that every site's config has the same keys, but it is still around 70 hand-written accessors, some of them dead (the TS8 ones), and some settings which should come from it are hard-coded elsewhere (_e.g._ the ConsDB URL).
* Package renaming - it would be good to finally deal with the name hangover of `rubintv_production`
* The worker's post-processing (binned images, metadata shards, ConsDB rows and Redis signals) is triggered by matching parts of each task's name, so renaming a task in `drp_pipe`, `ts_wep` or `donut_viz` would silently break things.
  This is a second implicit contract, with the pipeline packages rather than with RubinTV.
* The implicit, unenforced RA↔RubinTV contract - see below.

#### The RA↔RubinTV contract

As described in [The boundary between RA and RubinTV](#the-boundary-between-ra-and-rubintv), the coupling between the two systems is a set of conventions: the S3 key names and the content of the files, RubinTV's config of cameras, channels and columns, and the Redis key names and values.
These are maintained independently, in RA, in RubinTV, and, for the AOS plots' channel names, in `donut_viz` and `ts_wep` too, with no shared schema or package, and no contract tests (`donut_viz` and `ts_wep` do import RA's uploader for those plots, and RA's tests pin the names they import, but that only protects the upload path, not the plot names).
The failure modes that follow from this would all be silent:

* If RA renames a channel, or adds a new one, without a matching change to RubinTV's config, RubinTV indexes the new data but doesn't show it.
  There is no error, no warning and no test failure, and the old channel just stops growing until a human notices that something is missing.
* If RubinTV writes a `RUBINTV_CONTROL_*` key, or a value, which RA does not consume (a typo, a stale rename, a new control on one side but not the other), RA ignores it.
  RubinTV shows that the command was sent, and the read-back never changes, but nothing explicitly flags the difference between a command which will be acted on, and one which will always be a no-op.
* If RA changes the shape of its cluster-status streams, or adds a new worker set, RubinTV's cluster-status page will regress or miss it, as the stream names come from RubinTV's config, and a producer which has stopped looks the same as one with nothing new to report (there is no heartbeat here).
* AOS pipeline names and focal plane pattern names are hardcoded as plain strings on both sides, and don't even look the same: RubinTV sends `DANISH` and RA adds the `AOS_` prefix, and RubinTV sends `RAFT_CHECKERBOARD` and RA lowercases it.

Plausible fixes include: a shared schema package imported by both sides which defines the canonical names of channels, Redis keys, and pipeline/pattern identifiers; contract tests in CI which check that every RubinTV-known channel/key has a producer on the RA side and vice versa; RubinTV flagging a control whose read-back doesn't arrive; or, at the very least, a single source-of-truth document for channel and Redis key names which both sides reference in code.
