# Drone simulation and local AI tools

I build tools for running repeatable experiments in simulation and managing local AI work on Windows.

## [UAV vision in simulation](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking)

PX4, Gazebo and ROS 2 connect camera observations to simulated flight. The trial recorder saves landing errors and latency samples so you can check the results yourself.

| Experiment | Within 1.5 m | Median landing error |
| --- | ---: | ---: |
| [Colour baseline, three targets](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking/blob/main/results/landing_error.csv) | 9/9 | 0.73 m |
| [YOLO11n, one target](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking/blob/main/results/v05_yolo_real.csv) | 6/6 | 1.15 m |

Both sets are software-in-the-loop trials. They use different target sets. [Experimental map planning](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking/blob/main/results/map_receding_trials.md) is tracked separately and has yet to pass acceptance.

[Run the offline demo](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking#no-linux-yet-check-the-logic-in-ten-seconds) · [Unit and Docker checks](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking/actions/workflows/ci.yml) · [ROS integration](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking/actions/workflows/ros.yml) · [Troubleshooting guides](https://github.com/wuuu854-boop/uav-yolo-offboard-tracking/tree/main/skills)

## [DSH Bot](https://github.com/wuuu854-boop/dsh-bot)

A Windows workbench for DeepSeek Harness. Review pending decisions across bots, find earlier messages in context and export conversations to Markdown. Each bot has a separate workspace and Git-backed memory.

[Download the plugin](https://github.com/wuuu854-boop/dsh-bot/releases/latest) · [安装说明](https://github.com/wuuu854-boop/dsh-bot#安装) · [API guide](https://github.com/wuuu854-boop/dsh-bot/blob/main/docs/API.md) · [Browser and server checks](https://github.com/wuuu854-boop/dsh-bot/actions/workflows/checks.yml)

## Open source

I [proposed pinning the ROS packages to a matching PX4 release](https://github.com/monemati/PX4-ROS2-Gazebo-YOLOv8/pull/43) so the example builds against compatible message definitions.
