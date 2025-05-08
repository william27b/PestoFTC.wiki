# Getting Started with PestoFTC

This guide will help you get started with PestoFTC and show you how to implement basic functionality in your FTC robot.

## Prerequisites
- Completed [Installation Guide](Installation-Guide)
- Basic understanding of Java/Kotlin
- Familiarity with FTC SDK

## Basic Implementation

### 1. Setting Up Your Robot Class
```java
public class MyRobot extends LinearOpMode {
    private DriveController driveController;
    private DeterministicTracker tracker;
    private TeleOpController teleOpController;

    @Override
    public void runOpMode() {
        // Initialize your robot components here
        setDriveController(hardwareMap);
        setTracker(hardwareMap);
        setTeleOpController(driveController, tracker, hardwareMap);
    }

    private void setDriveController(HardwareMap hardwareMap) {
        // Example using MecanumController
        driveController = new MecanumController(hardwareMap);
    }

    private void setTracker(HardwareMap hardwareMap) {
        // Example using MecanumTracker
        tracker = new MecanumTracker.TrackerBuilder(
            hardwareMap,
            MOTOR_TICKS_PER_INCH,
            SHAPE_VECTOR,
            "frontLeft",
            "frontRight",
            "backLeft",
            "backRight",
            DcMotorSimple.Direction.FORWARD,
            DcMotorSimple.Direction.FORWARD,
            DcMotorSimple.Direction.FORWARD,
            DcMotorSimple.Direction.FORWARD
        ).build();
    }

    private void setTeleOpController(DriveController driveController, DeterministicTracker tracker, HardwareMap hardwareMap) {
        teleOpController = new TeleOpController(driveController, hardwareMap);
        // Configure IMU if needed
        teleOpController.configureIMU(RevHubOrientationOnRobot.LogoFacingDirection.UP, RevHubOrientationOnRobot.UsbFacingDirection.FORWARD);
    }
}
```

### 2. Basic Drivebase Setup
```java
// In your robot class
private DriveController driveController;

private void setDriveController(HardwareMap hardwareMap) {
    // For Mecanum drive
    driveController = new MecanumController(hardwareMap);
    
    // Configure motor directions
    driveController.configureMotorDirections(
        DcMotorSimple.Direction.FORWARD,
        DcMotorSimple.Direction.FORWARD,
        DcMotorSimple.Direction.FORWARD,
        DcMotorSimple.Direction.FORWARD
    );
    
    // Set motor modes
    driveController.setMode(DcMotor.RunMode.RUN_WITHOUT_ENCODER);
    driveController.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
}
```

### 3. Using the TeleOp Controller
```java
// In your robot's loop
@Override
public void runOpMode() {
    // ... initialization code ...

    waitForStart();
    
    while (opModeIsActive()) {
        // Update speed based on gamepad input
        teleOpController.updateSpeed(gamepad1);
        
        // Drive robot-centric
        teleOpController.driveRobotCentric(
            gamepad1.left_stick_y,
            gamepad1.left_stick_x,
            gamepad1.right_stick_x
        );
        
        // Get robot position
        Pose2D position = tracker.getCurrentPosition();
        
        // Get robot velocity
        Pose2D velocity = tracker.getRobotVelocity();
    }
}
```

## Next Steps

1. **Explore Components**
   - Review the [Core Components](Core-Components) documentation
   - Choose the features you need for your robot

2. **Implement Vision**
   - Check the [Vision System](Vision-System) guide
   - Set up camera processing

3. **Configure Drivebase**
   - Read the [Drivebase Systems](Drivebase-Systems) documentation
   - Implement appropriate drivebase for your robot

4. **Use Tuning Tools**
   - Review the [Tuning Tools](Tuning-Tools) guide
   - Use `DecelerationTuner`, `OdometryWidthTuner`, and `LocalizationTuner` for optimization

## Example Projects
Check out our example projects in the repository for more detailed implementations:
- Basic teleop control
- Autonomous routines
- Vision processing
- Path following

## Need Help?
- Check the [GitHub issues](https://github.com/william27b/PestoFTC/issues)
- Review the [documentation](Home)
- Join our community discussions 