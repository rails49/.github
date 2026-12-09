# Models

How a model is published, and how a consumer pins it, downloads it and checks
it. Renovate moves the pins: [`PINS.md`](PINS.md).

## Model tag

A model is published as a GitHub Release in the repository that trains it,
under a model tag apart from the runtime's `vX.Y.Z`. The tag is
`model-YYYY-MM-DD`, dated on the day it is published. A second one that day
adds `b`, a third `c`: `model-2026-12-08b`.

| Repository | Files |
| --- | --- |
| `rails49/detector` | `detector.onnx` (FP32, for the occupancy service), `detector_int8.ort` (INT8, for the browser), `detector.json` |
| `rails49/classifier` | `classifier.onnx`, `classifier.json` |

Each file keeps its name in every model tag. Renovate finds a pinned file in
a new model tag by its name. The publisher gives the trained files these names
before attaching them. The classifier's `uv run train` writes
`runs/baseline/<size>.onnx` and the JSON file beside it, the main model, with
a pair for each fold beside them that a model tag does not hold. The
detector's `detector/export_onnx.py` writes
`detector.onnx`, `detector.json` and `detector_int8.ort` in `detector/models/`,
with intermediate files beside them that a model tag does not hold.

The JSON file holds the values a runtime needs beside the model, and a
`format` field. Each runtime defines the one `format` value it reads, and
refuses a JSON file that states another, or none, so the JSON file must state
that value. Where each runtime gives it: for both detector runtimes, detector's
[`SPEC.md` § The JSON file beside a model](https://github.com/rails49/detector/blob/main/SPEC.md#the-json-file-beside-a-model);
for `rails49-classifier`, classifier's
[README § Python package](https://github.com/rails49/classifier#python-package).

The notes state:

- the commit of the r49 corpus the model was trained on;
- the figures of the previous model beside the new model's, from the run's
  score of the newest model tag on the held-out list;
- what was measured, and on which images. A person decides that a model is
  good enough; no gate does
  ([detector ADR 0007](https://github.com/rails49/detector/blob/main/docs/adr/0007-no-automated-model-gate.md)).
  A model not measured on held-out images says so.

## What a model trains on and is measured on

Both trainers follow these rules. The words are in
[`GLOSSARY.md`](../GLOSSARY.md).

- A run trains on r49 `main` as of its start and records the commit in its run
  directory. An option fixes the commit. A run from a local path records no
  commit, and a model from it is not published.
- A held-out image is never trained on, never chooses weights and never sets a
  threshold. The published model trains on every labeled-complete image that is
  not on the held-out list. The detector keeps about a fifth of those, in whole
  placements, as validation images: they choose its weights and are not trained
  on.
- A trainer stops, naming the images, when a placement has images on both
  sides of the list.
- There are three folds, over the labeled-complete images not on the list. A
  placement is whole and belongs to the archive of its first image. Archives
  are taken in order of id, and an archive's placements in order of their
  first image's filename. They are dealt to the three folds in turn, and the
  turn carries on from one archive to the next.
- A fold model trains on the other two folds for a fixed length and keeps its
  last weights. It predicts its own fold. The main model predicts the held-out
  images.
- Each run scores the newest model tag of its repository on the held-out list,
  with the code that scores the new model. Figures are given per archive and
  in total. With no model tag, the run says so.
- Each run writes its predictions to a file in its run directory, in the format
  occupancy defines
  ([rails49/occupancy#437](https://github.com/rails49/occupancy/issues/437)).
- A model tag's notes give the previous model's figures beside the new
  model's ([Model tag](#model-tag)).

## Publish a model

From the machine that trained the model, in the training repository's
checkout, with the files under their model tag names:

```bash
gh release create model-2026-12-08 --title model-2026-12-08 --notes-file notes.md \
  detector/models/detector.onnx detector/models/detector_int8.ort detector/models/detector.json
```

No workflow publishes a model: CI has no model.

## A consumer's pin

A consumer pins each file it loads with one pin: the file's download URL in
its model tag, and `#sha256=` with the file's sha256.

```text
https://github.com/rails49/<repository>/releases/download/<model tag>/<file>#sha256=<64 hex digits>
```

| Consumer | Where | Pins |
| --- | --- | --- |
| occupancy-service | `deploy/service.Dockerfile` | `detector.onnx`, `detector.json`, `classifier.onnx`, `classifier.json` |
| occupancy | `ui/modelCopy.ts` | `detector_int8.ort`, `detector.json` |

In a Dockerfile a pin is an `ARG`:

```dockerfile
ARG DETECTOR_ONNX=https://github.com/rails49/detector/releases/download/model-2026-12-08/detector.onnx#sha256=0f3c9b1e6d2a4c8e7b5f1a9d3e6c2b8f4a7d1e5c9b3f6a2d8e4c1b7f5a9d3e6c
ARG DETECTOR_JSON=https://github.com/rails49/detector/releases/download/model-2026-12-08/detector.json#sha256=7a1d4e8b2c6f9a3d5e1b7c4f8a2d6e9b3c5f1a7d4e8b2c6f9a3d5e1b7c4f8a2d
```

In TypeScript it is a string constant:

```ts
export const DETECTOR_ORT =
  'https://github.com/rails49/detector/releases/download/model-2026-12-08/detector_int8.ort#sha256=3b8e1f5a9c2d6e4b7f1a3c8d5e9b2f6a4c7d1e8b3f5a9c2d6e4b7f1a3c8d5e9b';
```

The URL and its sha256 stay on one line. A model's pins in one consumer name
the same model tag, and Renovate moves them in one bump PR.

## The build

At build time the consumer, for each pin:

1. downloads the URL without its `#sha256=` part;
2. checks the file's sha256 against the pin, and stops the build if it
   differs;
3. puts the file at a fixed path, under the name the model tag gives it.

Beside a detector model file it ships the detector's license, the AGPL, and
the model tag URL. The model tag URL is the pin with
`/releases/download/<model tag>/<file>#sha256=…` turned into
`/releases/tag/<model tag>`.

A consumer may leave its detector pins empty. What it builds then is in its
own doc: occupancy-service's
[README § Models](https://github.com/rails49/occupancy-service#models), and
occupancy's
[`docs/SYSTEM.md` § The model](https://github.com/rails49/occupancy/blob/main/docs/SYSTEM.md#the-model).
Renovate moves only a pin that is set; a person sets the first one.

## Try an unpublished model on a box

Build the occupancy service image with the file and deploy it:

1. Serve the folder that holds the exported files on the local network, for
   example `python3 -m http.server 8000`.
2. On a branch of occupancy-service, point the pins at those files, for
   example
   `ARG DETECTOR_ONNX=http://192.0.2.10:8000/detector.onnx#sha256=<sha256>`,
   and push it.
3. Deploy the branch: `scripts/deploy.sh <user>@<box> <branch>`. The box
   builds the image and starts it.

Delete the branch when done. A model that is good enough is published as a
model tag.
