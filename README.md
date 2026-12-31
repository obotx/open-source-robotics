# Open-source robotics for everyone

[![Project site](https://img.shields.io/badge/site-open--source--robotics-1d4172)](https://obotx.github.io/open-source-robotics/)
[![ObotX](https://img.shields.io/badge/ObotX-obotx.com-1d4172)](https://obotx.com)
[![DIY robot arm](https://img.shields.io/badge/build-DIY_robot_arm-e8742a)](https://github.com/obotx/open-source-diy-robot-arm)
[![3D-printed robot](https://img.shields.io/badge/build-3D--printed_robot-f08c22)](https://github.com/obotx/3D-printed-robot)
[![Licence](https://img.shields.io/badge/licence-see_LICENCE.md-555)](LICENCE.md)

![ObotX mobile manipulator: a wheeled base, a vertical column and a linear arm with a gripper](docs/images/mobile-manipulator.jpg)

ObotX builds an open, modular robot platform for physical manipulation experiments, algorithm development and technical education. The work covers mobile manipulators, pick and place, and the software around them.

This repository is the public overview: photographs, videos and links. CAD, firmware, simulation and build files live in the technical repositories listed below.

**Start with the table-top arm:** [open-source-diy-robot-arm](https://github.com/obotx/open-source-diy-robot-arm) — drawings, cutting files, assembly notes and control software for an open-source robot arm.

Project site: [obotx.github.io/open-source-robotics](https://obotx.github.io/open-source-robotics/)  
Company site: [obotx.com](https://obotx.com)  
Contact: [contact@obotx.com](mailto:contact@obotx.com)

> [!NOTE]
> The CAD models, firmware and parts lists are **not stored in this repository**. They are published in the technical ObotX repositories in [Where the technical files live](#where-the-technical-files-live). That is the answer to [issue #2](https://github.com/obotx/open-source-robotics/issues/2).

## Where the technical files live

| Repository | What you will find |
| --- | --- |
| [open-source-diy-robot-arm](https://github.com/obotx/open-source-diy-robot-arm) | Open-source DIY robot arm: STEP and DXF files, drawings, assembly, wiring and control software. [Project site](https://obotx.github.io/open-source-diy-robot-arm/) |
| [3D-printed-robot](https://github.com/obotx/3D-printed-robot) | 3D-printed mobile robot with a tilting arm: STL and STEP files, print list and control software. [Project site](https://obotx.github.io/3D-printed-robot/) |
| [diy-robot-kit](https://github.com/obotx/diy-robot-kit) | Assembled ObotX mobile manipulator: bill of materials, electrical diagram, firmware and Raspberry Pi software |
| [mobile-manipulator](https://github.com/obotx/mobile-manipulator) | ROS 2 and MuJoCo models of the mobile manipulator, including MoveIt motion planning and pick and place in simulation |
| [motion-planning](https://github.com/obotx/motion-planning) | Motion planning for mobile-manipulator pick and place |
| [robot-teleoperation](https://github.com/obotx/robot-teleoperation) | Hand and body tracking for teleoperating a robot arm, with ROS 2 examples |
| [digital-twinning](https://github.com/obotx/digital-twinning) | Image-to-mesh pipeline for digital twins of objects used in manipulation work |

## The platform

The photographs and videos already published with this project show a wheeled mobile manipulator: a vertical column, one or two linear arms, and a gripper. The same family of machines is used for pick and place on a bench, in a room, and outdoors.

| Assembled mobile manipulator | Arm extended |
| :---: | :---: |
| ![ObotX mobile manipulator standing against a green wall, with the arm folded along the column](docs/images/mobile-manipulator.jpg) | ![The same mobile manipulator with the linear arm raised and extended](docs/images/mobile-manipulator-extended.jpg) |

The photographs of the assembled robot come from [diy-robot-kit](https://github.com/obotx/diy-robot-kit). Build notes, the bill of materials and the firmware are in that repository.

### One arm and two arms

The overview videos show both a one-arm layout and a two-arm layout on a mobile base. Use them as a visual introduction. Dimensions, payload and other figures belong in the technical repositories, where they can be checked against the design files.

![Two-arm ObotX platform on a wheeled base, shown beside a human figure for scale](docs/images/two-arm-platform.jpg)

Demonstration clips from this repository:

- [Two-arm platform](docs/media/two-arm-platform.mp4)
- [Manipulation demo](docs/media/manipulation-demo.mp4)
- [Showreel](docs/media/obotx_showreel_small.mp4)
- [Tripod platform video](LQ_tripod_Github.mp4)

Full showreel on YouTube: [Meet Elon — your personal robot](https://youtu.be/cr1q8plvLYg)

![Still from the ObotX showreel: the mobile robot in a shop aisle](docs/images/showreel-still.jpg)

## Research, labs and robotics education

The platform is meant to be opened, measured and changed. Labs and classrooms can use the published arm and the printed robot as physical setups for kinematics, motion planning, teleoperation and pick and place. Simulation work in the ROS 2 repositories lets a team try the same tasks before a machine is on the bench.

A practical path:

1. Read this overview and watch the showreel.
2. Build or study the [open-source DIY robot arm](https://github.com/obotx/open-source-diy-robot-arm).
3. Use [diy-robot-kit](https://github.com/obotx/diy-robot-kit) for the assembled mobile manipulator.
4. Move to [mobile-manipulator](https://github.com/obotx/mobile-manipulator), [motion-planning](https://github.com/obotx/motion-planning) and [robot-teleoperation](https://github.com/obotx/robot-teleoperation) for ROS 2, planning and teleoperation.

## Related projects

- **[Open-source DIY robot arm](https://github.com/obotx/open-source-diy-robot-arm)** — the table-top arm, with files you can build from. Site: [obotx.github.io/open-source-diy-robot-arm](https://obotx.github.io/open-source-diy-robot-arm/)
- [3D-printed robot](https://github.com/obotx/3D-printed-robot) — printed racks, a driving base and a tilting arm. Site: [obotx.github.io/3D-printed-robot](https://obotx.github.io/3D-printed-robot/)
- [DIY robot kit](https://github.com/obotx/diy-robot-kit) — hardware and software for the assembled mobile manipulator
- [Mobile manipulator](https://github.com/obotx/mobile-manipulator) — ROS 2 Jazzy, Gazebo and MuJoCo
- [Motion planning](https://github.com/obotx/motion-planning) — planned pick and place
- [Robot teleoperation](https://github.com/obotx/robot-teleoperation) — camera-based arm teleoperation
- [Digital twinning](https://github.com/obotx/digital-twinning) — object meshes for simulation
- [ObotX on GitHub](https://github.com/obotx) — the rest of the organisation

## Videos and earlier artwork

These files stay in the repository as the original project media:

| File | Content |
| --- | --- |
| [obotx_showreel_small.mp4](obotx_showreel_small.mp4) | Short showreel |
| [LQ_tripod_Github.mp4](LQ_tripod_Github.mp4) | Tripod platform clip |
| [comparison_2.png](comparison_2.png) | Earlier comparison graphic |
| [robotic_tasks.png](robotic_tasks.png) | Earlier overview graphic |

## Licence

Licence terms are in [LICENCE.md](LICENCE.md). That file is unchanged: it states that the final licence is not ready yet, and that the content of this repository may not be used, exploited or distributed without prior and explicit consent from ObotX. Write to ObotX before any use.

The project site uses the [Barlow](https://github.com/jpt/barlow) typeface under the SIL Open Font License. See [licenses](licenses).

## Contact and collaboration

ObotX is a startup by Smart Devices P.S.A.

- Website: [https://obotx.com](https://obotx.com)
- Email: [contact@obotx.com](mailto:contact@obotx.com)
- X: [https://x.com/open_robotx](https://x.com/open_robotx)

For research use, teaching, or other collaboration, write to the address above.
