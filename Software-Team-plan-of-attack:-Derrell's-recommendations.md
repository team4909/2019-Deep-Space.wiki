There are my recommendations for the software team, as we get started on the 2019 project.

The software team goal should be to try to have all robot software completed (based on expected design) by the end of week 3, so that it is ready to incorporate into the robot with hardware as soon as that hardware is available.

Although there will likely be little, if any, autonomous code run during the initial 15 seconds of the match, there are a number of places where autonomous code will be highly useful to the operator, to quickly accomplish goals. To name a couple that immediately come to mind:
- The robot arriving at a hatch location will be difficult for a human driver to align and and hang the hatch, but could be very easy for software, reading sensors and actuating mechanisms, to accomplish. I suggest that once the robot is close to a hatch, a single button push by the operator should cause the robot to align, move in to where the hatch will be hung, hang it, then move out to clearly indicate to the operator that he/she is back in control.
- Climbing to Level 2 or Level 3 will be accomplished in nearly the same every way every single time, and begs to be automated. This is the "self-park" capability.

In order to accomplish that 3-week goal, the team will need to have early knowledge of basic capabilities, ready to pull from your "bag of tricks" as soon as the basic design is nearing completion. Regardless of what the robot design is, the following are areas that I highly recommend the software team become highly proficient with during week 1, while design work is in progress. Use one of the other existing robots, and write code that actually works, in the following areas:

- [ ] Be sure you know/understand the basic operation of `TimedRobot` and `IterativeRobot` methods, when they get called, and what you are expected to do, in code, in each method
- [ ] How to create and invoke a `Command` from software
- [ ] How to use that `Command` by invoking it from the new Smart Dashboard (which has some different name)
- [ ] How to chain `Command`s together, to run the next `Command` automatically when the predecessor `Command` completes
- [ ] Retrieve Robot camera video via the `CameraServer`, and display it on the laptop screen. This will be a crucial capability this year, so let's learn all about the various capabilities we might have with it.

Check off each of these as you are sure that you're completely up to speed on that task. I will add additional recommendations as we progress through Week 1 and onwards.

Hoorah! Here we go!
