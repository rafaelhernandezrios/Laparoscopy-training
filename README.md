# Adaptive laparoscopic suturing trainer

A Unity XR research prototype for practicing bimanual suturing. Five exercises progress from handling a needle to tying an intracorporeal knot. A configurable controller can adjust task difficulty from an external workload score. The default scene runs at a fixed baseline.

**Start here** · [Build the scenes](#build-the-scenes) · [Replay synthetic scores](#replay-synthetic-scores) · [Touch setup](Assets/SutureTrainer/HAPTICS_TOUCH_SETUP.md)

## Build the scenes

1. Clone the project and open the repository root in Unity Hub with **Unity 6000.4.9f1** ([editor version](ProjectSettings/ProjectVersion.txt)). Wait for package import and check the Console for compilation errors.
2. Save any scene edits before rebuilding. **SutureTrainer → Construir todo (materiales + escenas)** regenerates materials and scenes and updates the build list. Rebuild after changing the [scene builder](Assets/SutureTrainer/Editor/SceneBuilder.cs).
3. The builder opens `ST_00_Menu`. Use a configured XR rig with Quest controllers and press **Play**. The trigger operates the jaws and the primary button engages the clutch. The optional right-hand 3D Systems Touch setup requires the [Windows driver and plugin configuration](Assets/SutureTrainer/HAPTICS_TOUCH_SETUP.md).
4. Select an exercise. For a baseline session, keep **LoadSource** disabled. To test adaptation, open the target exercise scene directly and configure its GameManager before entering Play mode.

| Scene | Task |
| --- | --- |
| ST_01_ManejoAguja | Needle handling |
| ST_02_Anillos | Ring passage |
| ST_03_PuntoSimple | Simple stitch |
| ST_04_SuturaContinua | Running suture |
| ST_05_NudoIntracorporeo | Intracorporeal knot |

## Replay synthetic scores

This smoke test exercises the input path without an EEG device. XR input is still needed to operate the instruments.

1. Create `Assets/StreamingAssets/load_scores.csv` with the following synthetic values. Use a decimal point.
   
   ```csv
   y_pred
   1.30
   1.30
   0.40
   0.40
   0.40
   0.40
   0.40
   0.40
   2.50
   2.50
   2.50
   2.50
   2.50
   2.50
   ```
2. In the exercise scene, set **LoadSource → Mode** to **Replay**, enable the component and leave the default file, column and two-second stride. Start the exercise.
3. Check the Console for `Replay cargado: 14 ventanas`. If the component is missing, rebuild the scenes. If the file is missing, check the path relative to `Application.streamingAssetsPath`.
4. Inspect the adaptive trace after the session. An input sample does not guarantee a difficulty change. The controller smooths the score, requires persistence and enforces a cooldown. Disable LoadSource again for a fixed baseline.

## Workload interface

[LoadSource](Assets/SutureTrainer/Scripts/LoadSource.cs) also supports **Manual** for Inspector testing and **Udp** for external inference. The default UDP port is `5005`. Send one text score such as `1.37` per window (4 s window, 2 s stride). The sender is responsible for EEG preprocessing and inference. Raw EEG samples cannot be passed directly to this interface.

[AdaptiveDifficultyController](Assets/SutureTrainer/Scripts/AdaptiveDifficultyController.cs) starts at **d = 0.5** on a 0–1 scale. At the default settings, sustained low workload can increase difficulty by 0.08 and high workload can decrease it by 0.15. The nominal thresholds are 1.00 and 1.60, with hysteresis, three-window persistence and a 10 s refractory period. Calibrate the score scale before using a different estimator.

## Session data and research scope

[MetricsRecorder](Assets/SutureTrainer/Scripts/MetricsRecorder.cs) records time, movement economy, errors, precision and trajectories. Check Unity's `Application.persistentDataPath` for session exports. With trace logging enabled, look under `SutureTrainer/carga_adaptativa_*.csv`. Keep participant records outside version control.

For reproducibility, record the commit, scene, input device, score source and controller settings with each run. Synthetic playback checks software behavior only. Training efficacy and live EEG performance require separate evaluation.
