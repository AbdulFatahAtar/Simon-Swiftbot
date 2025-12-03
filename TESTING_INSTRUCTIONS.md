# Testing Instructions for Simon Says Game

## Overview

This document explains how to test the Simon Says game with the SwiftBot robot hardware.

## Prerequisites

1. **SwiftBot Robot**: Ensure your SwiftBot robot is connected and powered on
2. **SwiftBot API**: The `SwiftBot-API-6.0.0.jar` file must be available
3. **Java Environment**: Java must be installed and configured

## Running Tests

### 1. Compile the Test File

```bash
javac -cp SwiftBot-API-6.0.0.jar src/test/java/GameTest.java
```

### 2. Run the Tests

```bash
java -cp .:SwiftBot-API-6.0.0.jar:src/test/java GameTest
```

**Note**: On Windows, use `;` instead of `:` for the classpath:
```bash
java -cp .;SwiftBot-API-6.0.0.jar;src/test/java GameTest
```

## Test Categories

### Logic Tests (No Hardware Required)
These tests verify game logic without requiring robot hardware:
- **Test 1**: Button Input Handling (uppercase/lowercase)
- **Test 2**: Button Color Mapping
- **Test 3**: Sequence Generation
- **Test 4**: Game Flow - Correct Sequence
- **Test 5**: Game Flow - Incorrect Sequence

### Hardware Tests (Requires Connected Robot)
These tests actually trigger robot hardware and require a connected SwiftBot:

- **Test 6**: Button Light State Changes
  - Tests turning each button light on/off
  - Verifies lights change colors (Red, Green, Blue, Yellow)
  - **What to observe**: Each button should light up in its assigned color

- **Test 7**: Sequence Display with Button Lights
  - Displays a sequence by lighting up buttons
  - Simulates the `showSequence()` method
  - **What to observe**: Buttons should light up in sequence: A (Red), B (Green), X (Blue), Y (Yellow)

- **Test 8**: Celebration Dive Movement
  - Tests the V-shape movement
  - Actually moves the robot
  - **What to observe**: Robot should move forward-left, then forward-right in a V-shape

- **Test 9**: Full Game Scenario
  - Complete game simulation with all hardware interactions
  - **What to observe**: 
    - Button lights should display sequence
    - User input feedback via lights
    - Celebration dive movement

## Running the Actual Game

To run the full game (not just tests):

```bash
# Compile
javac -cp SwiftBot-API-6.0.0.jar src/main/java/Main.java

# Run
java -cp .:SwiftBot-API-6.0.0.jar Main
```

## Troubleshooting

### Button Lights Appear White

If button lights appear white instead of colored:
1. Check that the SwiftBot API version supports colored button lights
2. Verify the robot firmware is up to date
3. Try calling `fillButtonLights()` before using individual button lights
4. Some SwiftBot models may have hardware limitations

### Robot Doesn't Move

If the celebration dive doesn't execute:
1. Ensure the robot is on a flat, clear surface
2. Check that the robot has sufficient battery
3. Verify the robot is properly connected
4. Check for error messages in the console

### Tests Fail with Connection Errors

If you see connection errors:
1. Verify the SwiftBot is powered on
2. Check USB/Bluetooth connection
3. Ensure the SwiftBot API can detect the robot
4. Try restarting the robot

## Expected Behavior

### Button Lights
- **Button A**: Should light up in **Red**
- **Button B**: Should light up in **Green**
- **Button X**: Should light up in **Blue**
- **Button Y**: Should light up in **Yellow**

### Celebration Dive
- Robot moves forward-left (diagonal)
- Stops briefly
- Robot moves forward-right (diagonal)
- Total movement: approximately 30 cm
- Movement speed: Based on score (faster for higher scores)

## Notes

- Hardware tests will only work with a connected SwiftBot robot
- If no robot is connected, hardware tests may show warnings but won't fail
- Logic tests will always run regardless of hardware connection
- The actual game (`Main.java`) requires a connected robot to function properly




