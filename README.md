# MultiSenseGolf: A Multimodal Sensor-Based Dataset for Golf Swing Motion and Shot Performance Analysis (sensor time-series subset)

Upstream dataset: **MultiSenseGolf: A Multimodal Sensor-Based Dataset for Golf Swing Motion and Shot Performance Analysis** — Harvard Dataverse Version `4.0` (https://doi.org/10.7910/DVN/LCCLLW, `doi:10.7910/DVN/LCCLLW`, Licence: `CC0-1.0`).
Companion publication: Oh et al. (2026), *Scientific Data*, `doi:10.1038/s41597-026-08648-4`.

## Scope of This BIDS Conversion
- **Participants**: 24 human golfers (`sub-P01`..`sub-P24`) spanning beginner, intermediate, and professional skill levels.
- **Converted Sensor Streams**: 2791 swing-level BIDS recordings totaling 3.1981 hours across:
  - `motion/*_tracksys-PerceptionNeuron_run-*_motion.tsv`: 21-joint full-body inertial motion capture (`189` channels: 3D Euler angles in `deg`, root-relative positions in `cm`, and joint angular velocities in `deg/s`).
  - `beh/*_recording-eyetrack_physio.tsv.gz`: Pupil Invisible binocular gaze coordinates (`gaze_x`, `gaze_y`) for swings with active eye-tracking.
  - `beh/*_task-golfswing_beh.tsv`: optical launch monitor shot performance metrics per swing.
- **Omitted Upstream Files**: Raw first-person view (`FPV`) `.mp4` videos and front-view RGB-D `.png` frame archives remain at the pinned Harvard Dataverse release (`doi:10.7910/DVN/LCCLLW`). Wall-clock Unix acquisition timestamps and professional teaching license strings were scrubbed during de-identification.

## Ethics
The study involving human participants was approved by the Institutional Review Board of the Gwangju Institute of Science and Technology (IRB approval number: HR-84-08-04).
