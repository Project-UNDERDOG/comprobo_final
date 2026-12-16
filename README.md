# comprobo_final

This is the website for our final project in Olin College of Engineering's Computational Robotics course. For our project, we made a Neato robotic vacuum make a map of its environment, detect if a person in that environment is pointing somewhere, and navigate to that location.

For a demo, documentation, and similar, see our [project website](https://project-underdog.github.io/comprobo_final/).

This README contains instructions for using our code.

## Project structure
This repository uses several submodules. This is primarily to allow us to update some of our dependencies easily. `underdog_behaviors` is an exception. It's where the bulk of our code lives, and it's a submodule because we anticipated using it as a dependency in a separate project, though this never came to fruition. 

The submodules are:
- `underdog_behaviors`: The main code for our project
- `neato-packages`: Code for using the Neato robot vacuum with ROS2, including a simulator
- `zed-ros2-wrapper`: The ROS wrapper for the ZED SDK, which publishes data from our stereo camera
- `zed-ros2-examples`: RViz plugins for visualizing ZED data, among other things
- `rosidl_generator_mypy`: Assists with generating Python interfaces for our custom ROS types

## How to run
### Prerequisites
After cloning this repository, run the following command to initialize the submodules:

```bash
git submodule update --init --recursive
```

This project uses the [Pixi](https://pixi.prefix.dev/latest/) dependency manager to provide environment isolation, flexibility, and ease of installation.

To install it:

> **Important:** Remove any `source /opt/ros/jazzy/setup.bash` lines from `~/.bashrc` before installing, they'll conflict with Pixi's environment management.

1. Install Pixi:
```bash
curl -fsSL https://pixi.sh/install.sh | bash
```

2. Add shell completion by appending the following line to `~/.bashrc`:

```bash
eval "$(pixi completion --shell bash)"
```

Now that Pixi is installed, it will automatically ensure all dependencies are downloaded and configured the first time a command is run.

Beyond Pixi, the only other dependency of this project is the ZED SDK. Install it by following [the instructions on the ZED website](https://docs.stereolabs.com/docs/development/zed-sdk/linux).

### Rviz
To run rviz, first copy the `zed_stereo.rviz` file from `src/underdog_behaviors/config` to `src/zed-ros2-examples/zed_display_rviz2/rviz2`. Then, run:
```bash
pixi run rviz
```
A more navigation-focussed view is also available by running:
```bash
pixi run rviz-nav
```

### Bagfile replay
The simplest way to experience the project is to replay the included bagfiles. To do this, see [the dedicated bagfile README](https://github.com/Project-UNDERDOG/underdog_behaviors/tree/main/bags/).

### Tests
To execute the included unit tests, run:
```bash
pixi run test
```
All tests will run, and tests that make plots will store them in `./plots`. Note: there is a failing test - the trajectory planning has a bug in a minority of cases that we didn't have time to trace down.

### Running on the Neato
Running on the physical Neato requires:
* Neato
* Zed Mini stereo camera
* 2x [Zed Mini 3D-printed mounting brackets](https://cad.onshape.com/documents/b2713b93d37641dbdf8a308c/w/4b06c7f7f9470ed85a1ffb27/e/dff25bb72871d3082b1543b1?renderMode=0&uiState=6b2217d8f43edabd2c5d89d4)
* USB 3.1+ USB-C cable, the longer the better

Turn on the Neato and plug the Zed Mini into your laptop. Then run, in separate terminals:
```bash
pixi run connect-neato <NEATO_IP_ADDRESS>
pixi run zed
```
Wait until the zed logs say something like "Pose Tracking enabled." This may take a few minutes, especially if you're running for the first time. Then, in a third terminal, run:
```bash
pixi run rviz
```
Once rviz opens, in a fourth terminal, run:
```bash
pixi run launch
```
This may immediately fail with an error about not being able to find the map frame. This is an error we were never able to track down. If this happens, try again a few times. If that doesn't help, stop everything, unplug and replug the Zed, and try again. 

Once you have all four programs running and happy, you can walk into the view of the Zed camera, raise your arms above your head to get its attention, and point somewhere with your right arm. The Neato should navigate to that location. Be ready to move your laptop with the Neato if you have a particularly short cable.

