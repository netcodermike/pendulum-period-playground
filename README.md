# Pendulum Period Playground

Watch a simulated pendulum and compare its period with the small-angle estimate.

![Running demo](docs/demo.webp)

[Open the browser app](https://surfingcoder.com/apps/pendulum-period-playground/)

## Run locally

Run the following command in this repository and open [localhost:8000](http://localhost:8000).

    python -m http.server 8000

This is the ideal point-mass pendulum in constant gravity with a massless rigid rod and no friction. The full period uses the complete elliptic integral through the arithmetic–geometric mean. The animation integrates the nonlinear equation with fourth-order Runge–Kutta.

Turn on **Show small-angle reference bob** to compare phases over the same elapsed time. Its teal outline shows the linearized motion for the same initial angle and length.

## Verify

Run the following command with Node.js 22 or newer.

    node --test

## Timing trials (browser)

Hold the length fixed. Compare a small swing with a wide release over ten cycles.

Choose **Capture A** below the workspace, adjust the controls, then choose **Capture B**. The two snapshots stay fixed while you experiment. Replace B to try another variation. A new A starts a fresh pair. Clear pair discards both without changing the current view. Captures are local to this page and disappear on reload.

![Two captured browser results](docs/comparison.webp)
