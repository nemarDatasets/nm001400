[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001400-blue)](https://doi.org/10.82901/nemar.nm001400)

# MultiSenseGolf: A Multimodal Sensor-Based Dataset for Golf Swing Motion and Shot Performance Analysis (sensor time-series subset)

Upstream dataset: **MultiSenseGolf: A Multimodal Sensor-Based Dataset for Golf Swing Motion and Shot Performance Analysis** — Harvard Dataverse Version `4.0` (https://doi.org/10.7910/DVN/LCCLLW, `doi:10.7910/DVN/LCCLLW`, Licence: `CC0-1.0`).
Companion publication: Oh et al. (2026), *Scientific Data*, `doi:10.1038/s41597-026-08648-4`.

## Scope of This BIDS Conversion
- **Participants**: 24 human golfers (`sub-P01`..`sub-P24`) spanning beginner, intermediate, and professional skill levels.
- **Converted Sensor Streams**: 2791 swing-level BIDS recordings, in two groups:
  - 1557 motion recordings `motion/*_tracksys-PerceptionNeuron_run-*_motion.tsv`: 21-joint full-body inertial motion capture (`189` channels: 3D Euler angles in `deg`, root-relative positions in `cm`, and joint angular velocities in `deg/s`). Total duration of these 1557 recordings from their `RecordingDuration` sidecar fields: 1.8001 h.
  - 1234 eye-tracking recordings `beh/*_recording-eyetrack_physio.tsv.gz`: Pupil Invisible binocular gaze coordinates (`gaze_x`, `gaze_y`) for swings with active eye-tracking.
  - One `beh/*_task-golfswing_beh.tsv` file per participant (24 files) holds the optical launch monitor shot performance metrics, one row per swing.
- **Sampling Rates** (verified from sidecars on disk):
  - Motion (`*_motion.json`, Perception Neuron Studio): nominal `SamplingFrequency` `96.0 Hz` in all 1557 recordings; per-recording `SamplingFrequencyEffective` ranges from `40.92 Hz` to `119.69 Hz`.
  - Eye tracking (`*_physio.json`, Pupil Invisible): nominal `SamplingFrequency` varies between recordings, from `70.67 Hz` to `151.12 Hz` across the 1234 recordings. 580 of the 1234 fall in 110–125 Hz; the most common band is 110–119 Hz (461 recordings).
- **Omitted Upstream Files**: Raw first-person view (`FPV`) `.mp4` videos, front-view RGB-D `.png` frame archives, bilateral foot pressure streams, and head-mounted inertial measurement unit (IMU) data (acceleration and angular velocity) remain at the pinned Harvard Dataverse release (`doi:10.7910/DVN/LCCLLW`). Wall-clock Unix acquisition timestamps and professional teaching license strings were scrubbed during de-identification.

## Events
This conversion contains no `*_events.tsv` files. Each golf swing trial is segmented into its own discrete `run-*` recording, so the swing boundaries are encoded in the recording list rather than as event markers within a continuous recording. Per-swing duration is given by `swing_duration_s` in `beh/*_task-golfswing_beh.tsv` (described in `beh/*_task-golfswing_beh.json`), alongside the shot metrics recorded for that swing.

## File Organization
Root directory:
- `dataset_description.json`: BIDS dataset metadata (name, version, source dataset, licence, ethics).
- `participants.tsv`: one row per participant (`sub-P01`..`sub-P24`).
- `participants.json`: data dictionary for `participants.tsv`.
- `CHANGES`: version history.
- `LICENSE`: CC0-1.0 licence text.
- `README.md`: this file.
- `.bidsignore`: excludes `.nemar/` from BIDS validation.
- `.gitattributes`, `.gitignore`: repository configuration.
- `.nemar/metadata.json`: NEMAR platform metadata.

Per participant, `sub-P01/` through `sub-P24/` each contain two directories:
- `motion/`:
  - `sub-PXX_task-golfswing_tracksys-PerceptionNeuron_run-NNN_motion.tsv` and `..._motion.json`: motion data and sidecar, one pair per swing run.
  - `sub-PXX_task-golfswing_tracksys-PerceptionNeuron_run-NNN_channels.tsv`: channel description, one per swing run.
- `beh/`:
  - `sub-PXX_task-golfswing_beh.tsv` and `sub-PXX_task-golfswing_beh.json`: per-swing shot performance metrics and sidecar, one pair per participant.
  - `sub-PXX_task-golfswing_run-NNN_recording-eyetrack_physio.tsv.gz` and `..._physio.json`: gaze data (gzip-compressed) and sidecar, one pair per eye-tracked swing run.

Run numbers (`run-NNN`) are not always shared between `motion/` and `beh/`. For example, `sub-P01` has motion runs 001–008 with no matching eye-tracking recording.

## Ethics
The study involving human participants was approved by the Institutional Review Board of the Gwangju Institute of Science and Technology (IRB approval number: HR-84-08-04).
