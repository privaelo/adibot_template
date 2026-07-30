# adibot_template

A ROS 2 mobile-robot base to fork for new projects. It ships the reusable half of
the adibot stack — robot description, base Gazebo simulation, and launch files —
with none of the project-specific behavior. Add your own task package alongside
`adibot/` and build on top.

## What's in here

- [`adibot/`](adibot/) - robot description (URDF/Xacro), base Gazebo sim, RViz
  config, and launch files. See its [README](adibot/README.md) for run
  instructions and troubleshooting.

That's it. Prediction, planning, control, task logic — those live in a package you
add per project.

## Setup

This repo is the `src/` folder of a ROS 2 workspace. Clone it there:

```bash
mkdir -p ~/dev_ws
git clone <your-fork-url> ~/dev_ws/src
```

Build from the workspace root (`~/dev_ws`, not this folder):

```bash
cd ~/dev_ws
colcon build
source install/setup.bash
```

## Run the base sim

```bash
ros2 launch adibot launch_sim.launch.py world:=path/to/your/world.sdf
ros2 launch adibot rsp.launch.py use_sim_time:=true
```

## Starting a new project from this template

1. Fork/clone this repo as your new project's `src/`.
2. Add your task package next to `adibot/` (e.g. `adibot_<task>`), depending on
   `adibot` for the robot description and sim.
3. Keep `adibot` as description/sim only — put behavior, planners, and controllers
   in your new package so the base stays reusable for the next project.
4. Fill in the placeholders in [`adibot/package.xml`](adibot/package.xml)
   (maintainer, license, description) and rename the package if you want a
   project-specific name.

## Notes

- The base uses a kinematic `VelocityControl` plugin (see
  [`adibot/description/gazebo_control.xacro`](adibot/description/gazebo_control.xacro)) —
  cmd_vel is executed exactly, with no wheel dynamics. Swap in a diff-drive plugin
  there if your project needs them. Sim-only.