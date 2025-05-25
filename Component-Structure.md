This document details the primary components of an Android application and how they interact within the Template repository. It covers the core Android application building blocks, their hierarchical relationships, and communication patterns. For information about the Android build process, see [Build Process](https://github.com/Vadym-Popovych24/Template/wiki/Build-Process), and for specifics on Activity lifecycle management, see [Activity Lifecycle](https://github.com/Vadym-Popovych24/Template/wiki/Activity-Lifecycle).

## Core Android Components
Android applications are composed of four fundamental component types, each serving a specific purpose in the application architecture:
![image](https://github.com/user-attachments/assets/4958d643-1543-4bcb-9b03-a72bba469f8c)

## Component Types and Responsibilities
The four main Android component types each have distinct responsibilities within the application architecture:
<html>
<body>
<table>
<tr>
<td>Component</td>
<td>Primary Responsibility</td>
<td>Lifecycle Management</td>
<td>Usage in Templates</td>
</tr>

<tr>
<td>Activity</td>
<td>User interface screens</td>
<td>Complex state transitions</td>
<td>Main entry point</td>
</tr>

<tr>
<td>Service</td>
<td>Background processing</td>
<td>Simple start/stop/bind</td>
<td>Optional for background tasks</td>
</tr>

<tr>
<td>Broadcast Receiver</td>
<td>Event handling</td>
<td>Temporary activation</td>
<td>Optional for system events</td>
</tr>

<tr>
<td>Content Provider</td>
<td>Data sharing</td>
<td>On-demand activation</td>
<td>Rarely included in basic templates</td>
</tr>

</body>
</html>