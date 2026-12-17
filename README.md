# Warman 2025: Project SEESAW robot

An autonomous ball-collecting robot built by Team 75 for the 2025 Warman Design and Build Competition at Monash University (MEC2402 Design Methods).

| CAD model | The real thing |
| --- | --- |
| ![CAD render of the robot at the start position](images/cad-setup.jpg) | ![Front view of the finished robot with hand-marked dimensions](images/robot-front.jpg) |

## The challenge

Every year the Warman sets a new task on a standard track. In 2025 the robot had to:

- start inside a 400 mm cube, weigh no more than 6 kg and run with no remote control
- collect a tennis ball, a racquetball and a table tennis ball placed at random on a 3 x 3 grid
- get over, under or around a tilting seesaw in the middle of the track
- drop all three balls into a 440 mm bunker and park in the end zone, all within 120 seconds

## How our robot works

- **Drive:** four mecanum wheels, so the robot can slide sideways along the narrow gap beside the seesaw. We added vector-based motor control late in the project so it could also drive at an angle.
- **Collector:** a rotating five-arm brush. The first arm catches and steadies a ball, then flexes back onto the next arm, which sweeps it up the ramp. Four arms weren't strong enough and six were too heavy, so we settled on five. Each arm is a rubber core with foam tips: the rubber gives the stiffness and the foam grips the balls.
- **Lower centre of gravity:** our first layout had the wheels under the base plate, which made the ramp too steep and pushed the brush far forward. We raised the motors relative to the ramp so the brush could sit closer to the body, which fixed the tipping problem.
- **Control and power:** Arduino Mega with a relay, running off a LiPo battery with an inline fuse.
- **Budget:** AUD 339.25 in total.

![CAD render of the brush sweeping balls up the ramp](images/cad-sweeping.jpg)

## My contribution

- Designed the robot's wooden frame and the side plates that mount the brush in SOLIDWORKS. The frame is 320 x 200 mm, and the side plate carries the brush axle on a 10 mm hole.
- Worked on the team's preliminary design submission.

![SOLIDWORKS detail drawing of the frame and brush mount](images/detail-drawing-frame-brush-mount.jpg)

## How it went

We scored **45 out of 240**. The robot picked up and held all three balls, but it couldn't get through the narrow gap beside the seesaw. Each subsystem worked on its own, but once everything was combined the mecanum drive wandered from run to run, and with no edge-detection sensors the robot had no way to correct itself.

## What I'd do differently

- **Add feedback:** edge-detection or ultrasonic sensors and wheel encoders so the robot can see where it is, instead of assuming it drives straight.
- **Build for robustness:** we chased a light, tidy build, which made the robot fragile and hard to service. Sturdier and easier to fix would have scored more.
- **Leave time for integration:** every part worked a week out, but putting it all together took far longer than we planned.

| Side view | Top view |
| --- | --- |
| ![Side view showing the brush arms, pivot arm and mecanum wheels](images/robot-side.jpg) | ![Top view of the electronics and battery](images/robot-top.jpg) |

## Files

- [`docs/Team-75-Warman-Final-Report-2025.pdf`](docs/Team-75-Warman-Final-Report-2025.pdf): the full team report, with CAD renders, design comparisons, detail drawings and meeting minutes.
- `images/`: CAD renders, my detail drawing and photos of the finished robot.

## Team 75

Hugo Gaulke (mechanical assembly), Xuechengjun Zhu, Matthew Rekas (CAD and 3D printing), Gus Torkington (electronics and Arduino programming) and Lehan Penuka Nalagamage (frame and brush mount design).

Coursework for MEC2402 Design Methods at Monash University, shared as a portfolio record.
