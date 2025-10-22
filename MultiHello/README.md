# MultiHello - Android Activity Lifecycle Demo

## Project Overview
This is a simple Android application demonstrating basic navigation between two screens and the Android Activity lifecycle.

## Features
- Two activities: MainActivity (Screen 1) and SecondActivity (Screen 2)
- Navigation button on Screen 1 that navigates to Screen 2
- Screen 2 displays "Welcome to Screen 2"
- All lifecycle methods (onCreate, onStart, onResume, onPause, onStop, onRestart, onDestroy) are overridden and logged in both activities

## Observations

### App Lifecycle Behavior
When switching between screens or minimizing the app, I observed the following lifecycle patterns:

**Navigating from Screen 1 to Screen 2:**
- MainActivity: onPause → onStop
- SecondActivity: onCreate → onStart → onResume

**Pressing back from Screen 2 to Screen 1:**
- SecondActivity: onPause → onStop → onDestroy
- MainActivity: onRestart → onStart → onResume

**Minimizing the app:**
- Current activity: onPause → onStop

**Returning to the app:**
- Current activity: onRestart → onStart → onResume

**Rotating the device:**
- Current activity: onPause → onStop → onDestroy → onCreate → onStart → onResume

### What I Learned About Activity Management in Android

1. **Activity Stack Management**: Android maintains a back stack of activities. When navigating to a new activity, the previous one is stopped but not destroyed, allowing quick restoration when returning.

2. **Lifecycle Transitions**: Activities don't jump directly from one state to another. They follow a predictable sequence through intermediate states, which is crucial for proper resource management.

3. **Configuration Changes**: Rotating the device causes the activity to be completely destroyed and recreated, which can lead to data loss if not handled properly with savedInstanceState.

4. **Resource Optimization**: Android pauses and stops background activities to free up resources, but keeps them in memory when possible for faster restoration.

5. **Foreground vs Background**: Only the activity in the foreground receives user input (onResume state). Background activities are paused or stopped, conserving battery and system resources.

## How to Run
1. Open the project in Android Studio
2. Connect an Android device or start an emulator
3. Run the app
4. Check Logcat to observe lifecycle method calls as you navigate and interact with the app

## Screenshots
Screenshots should be placed in the `/activity2/` folder of the repository.
