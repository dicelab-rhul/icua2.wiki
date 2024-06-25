# Matbii

This example can be found at: [here](https://github.com/dicelab-rhul/icua2/tree/main/example/matbii), see the README for additional details.
Below is a short guide for getting started with `matbii`.

## Install

This example can be installed as a `pip` package, it should install all the required dependencies and work out of the box. 
To from source, clone this repository, navigate to the `example` directory
```
git clone https://github.com/dicelab-rhul/icua2.git
cd example
pip install ./matbii
```
If you are interested in using eyetracking, install with the optional extra:
```
pip install ./matbii[tobii]
```
> NOTE: only tobii pro eyetrackers are supported currently.

## Run & Configure

Running is as simple as:
```
python -m matbii --config ./experiment-1-config.json
```
The `config` option specifies the path to a config file that contains various setup options, see table below:

| Configuration Option                | Type      | Description                                                     |
|-------------------------------------|-----------|-----------------------------------------------------------------|
| **experiment_info**                 | `dict`    | experiment configuration (see below)                            |
| - path                              | `string ` | path to directory containing task files.                        |
| - id                                | `string ` | ID of this experiment (typically associated with the experiment path). |
| - duration                          | `integer` | duration of the experiment (seconds), will auto-close upon reaching this time. |
| - meta                              | `dict`    | any meta data associated with the experiment.                   |
| **participant_info**                | `dict`    | participant information (see below)                             |
| - id                                | `string ` | ID of the participant                                           |
| - meta                              | `dict`    | any meta data associated with the participant (e.g. age)        |
| **enable_tasks**                    | `list`    | tasks to enable, one of more of: `"tracking", "system_monitoring", "resource_management"` |
| **window_x**                        | `integer` | x position of the UI window on the screen.                      |
| **window_y**                        | `integer` | y position of the UI window on the screen.                      |
| **window_width**                    | `integer` | width of the UI window.                                         |
| **window_height**                   | `integer` | height of the UI window.                                        |
| **window_title**                    | `string ` | title of the UI window.                                         |
| **window_background_color**         | `color  ` | background color of the UI.                                     |
| **window_fullscreen**               | `boolean` | fullscreen the UI?                                              |
| **window_resizable**                | `boolean` | allow resizing of the UI?                                       |
| **enable_video_recording**          | `boolean` | record the screen during the experiment?                        |
| **eyetracking_enabled**             | `boolean` | enable eyetracking? (requires a physical eyetracker & relevant dependencies)  |
| **eyetracking_calibration_check**   | `boolean` | run an eyetracking calibration check before running the experiment? |
| **eyetracking_throttle**            | `integer` | throttle high sampling rate eyetrackers to the given value (events/second) |
| **eyetracking_moving_average_n**    | `integer` | window size for eyetracking moving average smoothing            |
| **eyetracking_velocity_threshold**  | `float  ` | velocity threshold for fixation/saccade classification (NOTE: currently specified in normalized screen coordinates, this will be updated in latest version to use the gaze angle.) |
| **logging_level**                   | `string ` | logging level, one of: `"info", "debug"`                        |

See [experiment-1-config.json](https://github.com/dicelab-rhul/icua2/tree/main/example/matbii/example/experiment-1/experiment-1-config.json) for an example. Note that not all values need to be specified. Default values can be found: [here](https://github.com/dicelab-rhul/icua2/blob/main/example/matbii/matbii/tasks/config.schema.json).

### Experiment Configuration

Your experiment configuration directory should look like:
```
experiment-1
    ├── experiment-1-config.json
    ├── resource_management.json
    ├── resource_management.sch
    ├── system_monitoring.json
    ├── system_monitoring.sch
    ├── tracking.json
    └── tracking.sch
```
> NOTE: `experiment-1-config.json` does not need to be part of this directory, but it is often the most convenient place for it. 

> NOTE: Not all files need to be specified, only those that you want to override.

This directory contains the task files for running the experiments. These will override the default files that are defined as part of the `matbii` package. Below is a comprehensive guide to these files.


### Task Configuration  

Task configuration files (`.json` extension) are used to configure a tasks initial state and UI. The options are documented below:

#### System Monitoring

COMING SOON

#### Resource Management

COMING SOON

#### Tracking

COMING SOON

### Task Schedules

COMING SOON

## Eyetracking 

COMING SOON


