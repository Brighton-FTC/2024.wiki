## 👁 Computer Vision

In the autonomous period, **computer vision**, or identifying and locating April Tags / game pieces using a webcam, can be a complex but valuable method of play. Here are some suggestions both from us and FIRST.

* Attach the webcam using [this link](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Using-an-External-Webcam-with-Control-Hub). The "Sample Op Modes" are at the link below.
* Debug your Computer Vision OpModes on the Driver Station:

![image](https://github.com/Brighton-FTC/2024/assets/69071853/033896a5-3d82-473b-9abd-2c49f507e4e5)
* **Under any circumstances, start with [the sample OpModes](https://github.com/Brighton-FTC/2024/tree/main/FtcRobotController/src/main/java/org/firstinspires/ftc/robotcontroller/external/samples).** They provide quick ways of identifying **April Tags** and locating **game pieces** (with the TensorFlow Object Detection library).
* Use TensorFlow Object Detection and April Tags at first, then if you really want a challenge and have time after this, try [**training your own** TensorFlow Object Detection model using the FIRST Machine Learning Toolchain](https://ftc-docs.firstinspires.org/en/latest/ftc_ml/index.html) on the team's **custom Team Prop**. For FTC-ML to work, you will need a login - ask the lead teacher, Mr. S.
* TensorFlow Object Detection on game pieces hasn't worked too well in the past, but April Tags are quite easy to detect.