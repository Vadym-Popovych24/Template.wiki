## Purpose and Scope
This document describes the Android Activity lifecycle, its states, and transitions as implemented in applications created with this template. It explains the sequence of callback methods that are invoked when an Activity transitions between different states and provides guidance on how to implement these methods properly. For information about other components in the Android architecture, see [Component Structure](https://github.com/Vadym-Popovych24/Template/wiki/Component-Structure).

## Activity Lifecycle Overview
An Activity in Android represents a single screen with a user interface. Activities in your application will transition through different states during their lifetime, from creation to destruction, with the system calling specific callback methods at each transition.

### Activity Lifecycle State Diagram
![image](https://github.com/user-attachments/assets/484001ec-f691-496a-b604-5eb7fdd4039d)

## Lifecycle Callback Methods
The following table details each lifecycle callback method, when it's called, and its typical implementation purpose:

<table>
<tr>
<td><b>Method</b></td>
<td><b>Called When</b></td>
<td><b>Typical Implementation</b></td>
</tr>

<tr>
<td>onCreate()</td>
<td>Activity is first created</td>
<td>Initialize essential components, set content view, bind data</td>
</tr>

<tr>
<td>onStart()</td>
<td>Activity becomes visible to user</td>
<td>Initialize components that maintain UI</td>
</tr>

<tr>
<td>onResume()</td>
<td>Activity starts interacting with user</td>
<td>Start animations, acquire exclusive resources</td>
</tr>

<tr>
<td>onPause()</td>
<td>System is about to resume another activity</td>
<td>Pause ongoing actions, release shared resources</td>
</tr>

<tr>
<td>onStop()</td>
<td>Activity is no longer visible</td>
<td>Release resources not needed when activity not visible</td>
</tr>

<tr>
<td>onRestart()</td>
<td>Activity is restarting after being stopped</td>
<td>Prepare activity to be displayed again</td>
</tr>

<tr>
<td>onDestroy()</td>
<td>Activity is being destroyed</td>
<td>Clean up any resources before activity destruction</td>
</tr>

</table>

## Lifecycle Implementation Flow
The following diagram illustrates how the Activity lifecycle methods would be implemented in an application created with this template:
![image](https://github.com/user-attachments/assets/f3605ee8-581f-4fa1-9198-6af347172dc5)
![image](https://github.com/user-attachments/assets/55ef54eb-9697-45d1-803b-421555b81ac5)
![image](https://github.com/user-attachments/assets/710afd50-4ba9-469e-83ab-2a6dce649eed)

## Activity State and Instance Data
When an activity transitions through its lifecycle, instance data may be lost. The following diagram shows how state preservation works in the Activity lifecycle:
![image](https://github.com/user-attachments/assets/ed511979-8c31-496f-aba4-4ae5ac84430f)
![image](https://github.com/user-attachments/assets/e1df7d16-2550-4d58-9cdb-ad02c8926fb2)

## Common Activity Lifecycle Scenarios
### Scenario 1: Activity Launch and Exit
![image](https://github.com/user-attachments/assets/f8ef3435-0993-466a-97f8-e3f3da8fc37e)
### Scenario 2: Activity Temporary Obstruction
![image](https://github.com/user-attachments/assets/d6d2d136-88e1-4e1d-9dd5-61b4d4065a57)
### Scenario 3: App Process Killed in Background
![image](https://github.com/user-attachments/assets/637c822b-55d3-4647-8de5-b69b713b832f)

## Best Practices for Activity Lifecycle Implementation
### 1. Resource Management
<table>
<tr>
<td><b>Lifecycle Method</b></td>
<td><b>Resource Management Action</b></td>
</tr>

<tr>
<td>onCreate()</td>
<td>Initialize and bind resources needed throughout Activity lifecycle</td>
</tr>

<tr>
<td>onStart()/onResume()</td>
<td>Acquire resources needed for foreground operation (camera, location, etc.)</td>
</tr>

<tr>
<td>onPause()/onStop()</td>
<td>Release resources that shouldn't be used in background</td>
</tr>

<tr>
<td>onDestroy()</td>
<td>Release all remaining resources to prevent memory leaks</td>
</tr>

</table>

### 2. State Preservation
![image](https://github.com/user-attachments/assets/23cb20f2-f70c-4995-8547-84b70915979c)

## Lifecycle-Aware Components
Modern Android development often uses lifecycle-aware components to handle lifecycle events automatically:
![image](https://github.com/user-attachments/assets/ac01f50d-8ab1-4020-948e-6f1a6c1bf7a2)

## Common Pitfalls and Solutions
<table>
<tr>
<td><b>Pitfall</b></td>
<td><b>Description</b></td>
<td><b>Solution</b></td>
</tr>

<tr>
<td>Memory Leaks</td>
<td>Holding references to views or contexts in background threads</td>
<td>Use WeakReference or lifecycle-aware components</td>
</tr>

<tr>
<td>ANR (Application Not Responding)</td>
<td>Performing lengthy operations on the main thread</td>
<td>Move operations to background threads</td>
</tr>

<tr>
<td>Configuration Change Issues</td>
<td>Losing state during device rotation</td>
<td>Use ViewModel, onSaveInstanceState(), or savedStateHandle</td>
</tr>

<tr>
<td>Resource Leaks</td>
<td>Not releasing resources like Camera, Sensors</td>
<td>Ensure proper release in onPause/onStop</td>
</tr>

<tr>
<td>Inconsistent UI State</td>
<td>Updating UI after onStop</td>
<td>Check isAdded() for fragments, use LiveData for automatic lifecycle handling</td>
</tr>

</table>

## Summary
Understanding the Activity lifecycle is crucial for developing stable and efficient Android applications. Proper implementation of lifecycle methods ensures:
1. Efficient resource usage
2. Smooth user experience
3. Prevention of application crashes
4. Proper state preservation

Applications built with this template should follow these best practices to ensure optimal performance and stability as users navigate through the application.