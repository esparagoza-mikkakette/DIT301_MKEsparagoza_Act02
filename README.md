## What I Observed About the App Lifecycle

When switching between screens, the lifecycle methods are called in a specific order. Going from Screen 1 to Screen 2, the first activity pauses and stops while the second one starts. When pressing back, the second activity gets destroyed and the first one restarts.

When minimizing the app, the current activity pauses and stops. When returning to the app, it restarts and resumes. Rotating the device destroys and recreates the activity completely.

## What I Learned About Activity Management in Android

Android keeps activities in a stack. When you open a new screen, the old one stays in memory but stops running. This makes it faster to go back. Activities go through multiple states (create, start, resume, pause, stop, destroy) instead of just on/off. This helps Android manage memory and battery efficiently. Only the visible activity receives user input.
