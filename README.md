# Balancing a two-wheeled robot

[Watch the robot video](./Robot_Video.mp4) · [Open the control project](./Inverted_Pendulum_Control.pdf)

When the robot tips forward, the wheels need to move forward too. That brings the base back under the center of mass. The hard part is deciding how quickly to move without sending the robot too far in the other direction.

## From the model to the robot

We treated the body as an inverted pendulum and worked out how a small tilt develops near the upright position. We then used recorded data to estimate the system dynamics and studied the response of a digital controller in MATLAB.

The open-loop response is a useful starting point. A small disturbance can grow on its own, so a settling time only becomes meaningful once the feedback loop stabilizes the motion.

Watch the wheels in the video first. Then look at the control model with that motion in mind. The wheel movement is how the controller corrects the tilt.
