
## Introduction

This tutorial describes an alternate way for **FTC Blocks teams** to detect the POWERPLAY Signal Sleeve using **AprilTag**.

The 'officially suggested' technology is [**FTC-ML**](https://ftc-docs.firstinspires.org/ftc_ml/index.html), using Machine Learning to train a custom [**TensorFlow Lite**](http://ftc-docs.firstinspires.org/programming_resources/vision/tensorflow_pp_2022/tensorflow_pp_2022.html) model.  The resulting model of a team's Sleeve can be used in [**Blocks**](https://ftc-docs.firstinspires.org/ftc_ml/implement/blocks/blocks.html) or [**Java**](https://ftc-docs.firstinspires.org/ftc_ml/implement/obj/obj.html) Sample OpModes for TensorFlow Object Detection (TFOD).

FTC teams are free to use other methods to detect the Sleeve.  Blocks or Java teams can use a [**color sensor**](https://www.revrobotics.com/rev-31-1537/), which works best at close range.   Detecting color or other simple features via webcam (without TFOD) is also possible.
image 001

A popular webcam-based technology is **AprilTag**, a scanned image similar to a QR Code.  Its effectiveness and quicker set-up have drawn many teams who program in Java, especially teams using Android Studio.

<i>AprilTag is a type of **visual fiducial**, or fiducial marker, containing information and designed for easy recognition.</i>
Blocks teams will use three major resources here:

- **AprilTag**: an open-source library for scanned images

- **EasyOpenCV**: an FTC-optimized version of OpenCV, an image processing library

- **myBlocks**: custom Blocks created in OnBot Java (OBJ)

These topics are covered below, in order.

<i>This capability exists for an FTC Robot Controller (RC) running Android 7 and and higher. Moto G 2nd Gen and Moto G 3rd Gen RC phones cannot use this feature.</i>

## AprilTag Overview

Developed at the University of Michigan, [**AprilTag**](https://april.eecs.umich.edu/software/apriltag) is a type of 2D barcode, like a simplified QR Code.

010 image

These samples represent different formats, or **families**.  Here you will choose a single AprilTag family, then choose 3 tags from that family.  Each tag will represent the POWERPLAY parking objective of Zone 1, Zone 2 or Zone 3.

We suggest a common family called **36h11**.  They're very nice people.

Download {**this PDF file**](link) showing the **numbers 0 through 20** from the 36h11 family -- save it on your computer in a new folder called "AprilTag for Blocks".  Other files will be stored here.

Which images to put on the Sleeve?  Here we'll make the obvious and boring choice of the numbers 1, 2 and 3.  You are free to choose other standard ID codes, from any family, or generate your own custom AprilTags such as "Manny", "Moe" and "Jack".

020 image

Later you can print and attach, or otherwise display, these images on a Signal Sleeve in accordance with FTC Game Manual 1, Section 7.5, as amended.

## AprilTag Library

You are welcome to study AprilTag's advantages and how it works.  But you can use them without learning those details.  This is the benefit of **libraries** in programming -- other people have figured out those details, allowing you to focus on your own project goals.

<i>Many people drive cars, without knowing how an internal combustion engine works.  Just turn the key, and step on the gas pedal.<i>

We need only one file, containing the AprilTag library.  This is called an Android Archive or **`.aar` file**.  Download the following file, saving it in the same folder called "AprilTag for Blocks":

https://repo1.maven.org/maven2/org/openftc/apriltag/1.1.1/apriltag-1.1.1.aar

Where do `.aar` files come from?   Sometimes the developer of a library or repository makes an Android Archive (.aar) or Java Archive (.jar) available for public download, to encourage its use.

In this case, the open-source AprilTag project is now coded in C and Python, but no longer in Java.  An FTC developer @Windwoes used JNI code to create this `.aar` file that's compatible with Java.  Hooray!

This file was publicly released on Dec. 6, 2022 [**here**](https://github.com/OpenFTC/EOCV-AprilTag-Plugin/issues/4), now with the Dec. 22, 2022 update to version 1.1.1.

## EasyOpenCV Library

[**EasyOpenCV**](https://github.com/OpenFTC/EasyOpenCV#readme) is an FTC-optimized version of [**OpenCV**](https://opencv.org/), an open-source computer vision library providing many ways to capture and process images from cameras.

At the EasyOpenCV repository, its developer @Windwoes provides an Android Archive that supports FTC myBlocks.  At the following page, download only the `.aar` file, saving it in the same folder called "AprilTag for Blocks":

https://github.com/OpenFTC/EasyOpenCV/releases/tag/v1.5.2

image 050

Again, you are welcome to learn all about EasyOpenCV's [**useful features**](https://github.com/OpenFTC/EasyOpenCV#documentation) and how they work.  In this tutorial, we will focus on detecting an AprilTag on a Sleeve.

## Add Libraries to OnBot Java

Turn on your Robot Controller (Control Hub or RC phone), and connect your computer to its WiFi network as usual.  In the Chrome browser, open the FTC programming interface and click `OnBotJava`.

At the top left, click the large black "Upload" arrow (see green circle below).  Navigate to your "AprilTag for Blocks" folder, and upload both **`.aar` files, one at a time:

- `apriltag-1.1.1.aar` 

- `EasyOpenCV_v1.5.2_OBJ_bundle.aar`

image 070

As shown above in the yellow rectangle, this action creates a folder called ExternalLibraries containing the two uploaded library Archive files.

## Java Methods

These two libraries provide many Java classes related to AprilTags and computer vision.  Below we will we create Java methods or commands that use these classes.

And, we want to make these methods available to Blocks, in the form of myBlocks.

To proceed, you will need to read and generally follow some Java code.  Not to worry!  The following two tutorials should allow you to understand what the Java code is doing.

Read at least the first 4 sections of this tutorial on myBlocks:

http://ftc-docs.firstinspires.org/programming_resources/shared/myblocks/index.html

And read about External Libraries here:

http://ftc-docs.firstinspires.org/programming_resources/shared/external_libraries_blocks/external-libraries-blocks.html

Pay attention to Step 3B, where a library method is provided to a Blocks user with a myBlock.

## Create myBlocks

With that background, now we start our coding.

Here we have two goals:

- use library methods to actually interpret any detected AprilTags

- **annotate** these methods to appear as myBlocks

Annotation is simply one command placed **immediately before** each method to be available in Blocks.  From the tutorials, here's an example annotation:

```java
@ExportToBlocks (
    comment = "This myBlock returns the hypotenuse (longest side) of the right triangle" +
              " with legs whose lengths are specified by the two given numbers.",
    tooltip = "calculate hypotenuse of 2 sides",
    parameterLabels = {"side a", "side b"}
)
```

<i>Optional annotation labels are `heading` and `color`.  Fun to try!</i>

Download the following Java file to your computer, again in the "AprilTag for Blocks" folder.

code link

AprilTagSimpleBlocksWebcam.java

Now upload that file to OnBot Java, by clicking the large black Plus sign (green circle below).

image 090

Read through the Java code, looking at each method and its myBlock annotation.  Each one will be a purple myBlock that appears in the Blocks menu, under Java Classes.  More on that below.

Each annotation includes a short comment describing the method.  In general we'll use these methods in the order they are defined:

- createAprilTagDetector()

- startAprilTagDetector()

- getAllDetections()

- getHowManyDetections()

- getOneDetection()

- getID()

- closeAprilTagDetector()

This Java file is a simplified version of [**a more capable sample**](link) provided by @Windwoes.  It can provide location and orientation information -- something to consider!

## Webcam Access

Finally we must set up the connection to the webcam, and the tools to process its images.

<i>EasyOpenCV does **not** use Vuforia to access the webcam, as for TensorFlow Object Detection (TFOD).  Instead it uses OpenCV software.</i>

First we create a "pipeline", the steps to collect and process images from the camera.  You can learn more about pipelines [**here**]
(https://github.com/OpenFTC/EasyOpenCV/blob/master/doc/user_docs/pipelines_overview.md).

Download the following Java file to your computer, again in the "AprilTag for Blocks" folder.

code link

https://github.com/OpenFTC/EOCV-AprilTag-Plugin/tree/master/examples/src/main/java/org/firstinspires/ftc/teamcode

image 078

AprilTagDetectionPipeline.java

Now upload that file to OnBot Java, by clicking the large black Plus sign (green circle below).

image 080

There's no need here to study this Java code; it's highly technical and won't be edited for this exercise.  The program collects a camera image using OpenCV, searches it for one or more AprilTags, and draws a colorful box projecting from each AprilTag.  This pipeline can also provide location and orientation data, but we focus here on simply recognizing the ID code of any detected AprilTag.

## Build Everything

Still at the OnBot Java screen, click the round wrench icon at lower right.  This compiles all the code appearing  at the left-side menu, preparing it to actually run.

image 100

Any **build errors** must be resolved before proceeding.  Carefully read the messages for the filename, line number and type of error.  If you had other OnBot Java programs with serious problems, consider Download and Delete, or **comment out** all their code with <CTRL> <A> and <CTRL> </>.
Continue this, until clicking the Build Everything icon gives "Build SUCCESSFUL!".

## Blocks Programming - Part 1

At last!  Let's make a Blocks OpMode to detect an AprilTag.  Click `Blocks` at the top red interface bar.

Click `Create New Op Mode`, name it `mySample_AprilTagWebcam`, then click `OK`.  You don't need an existing Sample OpMode -- you will use your own custom myBlocks!

First change the OpMode type from TeleOp to Autonomous; this sample will not use the gamepads.

At the left side menu (palette or toolbox), see the new entry called `Java Classes`.  Click that to see all classes that contain myBlocks.

Your class is called `AprilTagSimpleBlocksWebcam`, the name of the Java file containing the methods.  You reviewed the 7 methods above, and now they appear as purple myBlocks.

Any parameters appear as pre-filled sockets.  These default values can be edited directly in Blocks, if needed.

At the Variables menu, click `Create variable...` to make a new variable called "myDetector".  This is the name of the overall pipeline to collect and process webcam images.

image 500

image 510 

image 520

Place the first two myBlocks in the INIT section of your OpMode, before `waitForStart`.  The default parameter values don't matter, for our simple task of detecting an AprilTag ID code.

<i>Technical notes: fx, fy, cx, cy are **lens intrinsics** (camera calibration) and are only important if you want good 6-degree-of-freedom **pose data** (position and orientation) from the AprilTag target.  If you care only about ID detection, having them correct doesn't matter.  If you do want them correct, you can copy them from the webcam calibration file in the SDK, or, you can use [**3DF Zephyr**](https://www.3dflow.net/3df-zephyr-photogrammetry-software/).  These values are specific to a camera and resolution.  For example, these default values are for a Logitech C920 webcam at 800 x 448 pixels.</i>

530 image with 2 INIT blocks 

In this example, we will use the INIT period only for **starting** the pipeline.  Actual evaluation of the images will begin **after** touching the START button on the Driver Station.

Later you could begin evaluating the Sleeve images before START, but don't let your code "decide" too quickly on the final ID tag!  FTC field randomization might take a while, or it might be re-done, or your camera might pick up confusing background motion and images before the actual start of Autonomous.

## Camera Stream

We can already test this INIT portion of the OpMode, to verify the pipeline is working.

Click `Save OpMode`, then connect your Driver Station device (Driver Hub or DS phone) to the Robot Controller.

Select your OpMode from the Autonomous menu, turn off the 30-second timer, then touch `**INIT**`.  Stop there!

Touch the 3-dots menu icon at top right, and select the new item `Camera Stream`.  This should be familiar from your work with TFOD.  The display shows the webcam's view; touch the image to update it.  (It's not live video, to conserve bandwidth.)

Now point the webcam at these AprilTag ID codes of 1, 2 and 3.

020 image

<i>You could also open the PDF file containing the numbers 0 through 20, in the family 36h11.  Or do a Google search of AprilTag images; you should get many recognitions.</i>.

610 image

Refresh the Camera Stream.  Wow!  You should see colorful boxes projecting from the detected AprilTags.  These boxes can help with pose data (position and orientation), but we simply want to verify that your OpMode's detection is working.  Hooray!

<i>Look closely to see the X, Y and Z axis at the center of each AprilTag; they are green, red and blue, respectively.  You can also see the larger blue and green box protruding from each AprilTag.  These are all indicators related to **pose** (position and orientation), beyond the scope of this tutorial. 
 Yes, you could navigate based on the Signal Sleeve!</i>

Select `Camera Stream` again from the 3-dots menu to close it.  Stop the OpMode, there's nothing to run yet.

Now you know the webcam and pipeline are working properly.  Turn off the Driver Station, to preserve battery life.

## Blocks Programming - Part 2

Under the Variables menu, choose `Create New Variable`, call it `allDetections`.

Assign this new variable with `getAllDetections`, specifying your pipeline name `myDetector`.

image 645

Now the new variable contains the data from any and all detected AprilTags.

Place this expression inside the green `repeat while` loop, just after the blue comment `Put loop blocks here`.

<i>`allDetections` is a Java array, or list, of all detections (if any) and their data.  Each detection in the list has an index number, starting with zero.</i>

Create another new Variable, called `numberOfDetections`.

Assign this with `getHowManyDetections`, specifying the collected set of `allDetections`.

image 650

Place this in the OpMode, just after the `getAllDetections` myBlock.

Now let's find out if anything was found in the current loop cycle.

From the Logic menu, select or build a Block with IF DO, ELSE IF DO, ELSE.  For now, keep it floating in the open white workspace -- easier to see what you're building.

In the FTC POWERPLAY Autonomous phase, you probably care about 3 scenarios: no detections, 2 or more detections, or (best of all) exactly one detection. 
 Set these up in your Logic structure.

image 660

Add a message for the 2 scenarios that don't call for action.

image 670

For the 'exactly-one-detection' scenario, make a new Variable to hold its data, called `singleDetection`. and assign it with `getOneDetection`, index 0 (the first and only one).

image 680

Place this in the `else` branch of the IF-DO structure.

Finally we can extract what we want, the ID code.  Make another new Variable called `detectedID`, and assign it with `getID`.

image 690

Place this below the `getOneDetection` myBlock.

Display this result on the DS screen:

telemetry image 700

Add this as the third and final item in the `else` branch of the IF-DO structure.  Review this structure to make sure the logic is clear to you.

Now place the If-Do structure into the OpMode, after the green `getHowManyDetections` myBlock, and before `Telemetry.update` which sends any `addData` messages to the Driver Station screen.

Done!  Click `Save Op Mode`, turn on the Driver Station, and run this OpMode.

Touch INIT, and preview the `Camera Stream` -- always a good idea to check camera angle and distance, and verify the pipeline is working.

Select `Camera Stream` again to close it, then touch the START arrow.

Observe your Telemetry, and have fun!

## Modify for Autonomous

This tutorial brings you to the same place as the official [**Blocks TFOD Sample OpMode**](http://ftc-docs.firstinspires.org/programming_resources/vision/blocks_tfod_opmode/blocks-tfod-opmode.html) for recognizing the standard POWERPLAY Signal.  Namely, the infinite While loop can report a correct recognition -- forever.

You must decide how the loop should **stop repeating**.  Your OpMode now loops until the Stop button is touched (`while opModeIsActive`).

Some choices for ending the loop:
- (a) immediately upon any detection (even if multiple)
- (b) immediately upon a single detection (and no others)
- (c) save "x" number of single detections, use the most frequent
- (d) loop for time, use only the last single detection
- (e) loop for time, use the most frequent detection
- (f) ...any other process or logic for choosing

To help decide, carefully observe the Telemetry data on the Driver Station screen.  Or consider saving the detection data to a spreadsheet, for later evaluation (see separate article on [**FTC Datalogging**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Datalogging).
To exit based on time, see the separate article on [**FTC Timers**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers-in-FTC-Blocks).  Scroll down to its first example, [**Loop for Time**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers-in-FTC-Blocks#1-loop-for-time).

This tutorial made it easier to use the very simple choice (b): exit the loop when one (and only one) AprilTag has been detected.    At that moment, the Variable `detectedID` contains the number 1, 2 or 3 needed for Autonomous parking.

image 710

Here's an alternate way to exit the loop

715 

Both of these have a problem: what if no AprilTag is ever detected?  Your robot will sit there for the entire Autonomous period.

Consider a time limit, established in the INIT section:

This example also covers the risk that `detectedID` is **never assigned** a detected value of 1, 2 or 3.  If its value is still 999, there was no detection and you can decide what the robot should do.

Or, just pre-assign a default code to `detectedID`, and treat it as a real detection.  <i>What's the expected value of a 1/3 chance of 20 points?</i>

## Deactivate Pipeline

You now have no further use for the pipeline of webcam images being collected and processed.  To save CPU cycles, use this myBlock:

image 800

image closeAprilTagDetetector

Place this Block immediately after exiting from the green `repeat while` loop.

## Robot Driving

You can now use a 3-way IF structure to drive the robot to the correct POWERPLAY parking zone.

Use Blocks Functions for each sequence of driving actions.  This may include first scoring the preloaded Cone, and perhaps more, before parking.
image 800 parking

## Slam Jam

Did we really need all those intermediate Variables?  For the learning opportunity, yes.

But if you are confident that the correct AprilTag ID code will always be detected immediately, this is possible:

750 slam jam

Needs less code... and more luck!

## Summary

This tutorial described how Blocks teams can detect the Signal Sleeve in POWERPLAY using a fiducial image similar to a QR Code.

It requires learning about three major resources:
- AprilTag: an open-source library for scanned images
- EasyOpenCV: an FTC-optimized version of OpenCV, an image processing library
- myBlocks: custom Blocks created in OnBot Java (OBJ)

This method should be compared to other ways to earn the Sleeve parking bonus, including FTC Machine Learning to develop a TensorFlow Lite model.

This tutorial brings the reader to the same place as the official [**Blocks TFOD Sample OpMode**](http://ftc-docs.firstinspires.org/programming_resources/vision/blocks_tfod_opmode/blocks-tfod-opmode.html) for recognizing the standard POWERPLAY Signal.  Namely, the infinite `repeat while` loop can report a correct recognition -- forever.  A few choices are provided, but the reader must decide how to proceed from there.  

