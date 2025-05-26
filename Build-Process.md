This document describes the Android build process implemented in the Template repository. It explains how source code is transformed into a final APK (Android Package), covering the build configuration files, build phases, and customization options. For information about the overall component structure of an Android application, see [Component Structure](https://github.com/Vadym-Popovych24/Template/wiki/Component-Structure), and for resource organization details, see [Resource Organization](https://github.com/Vadym-Popovych24/Template/wiki/Resource-Organization).

## Build Configuration Files
The Android build system is based on Gradle and uses several configuration files to define how the application is built.
## Key Build Configuration Files
![image](https://github.com/user-attachments/assets/317a4774-de4d-4486-8c26-2d51f67854b3)
### Build Configuration File Hierarchy

In a standard Android project template, the following configuration files control the build process:

<html>
<body>
<table>
<tr>
<td><b>File</b></td>
<td><b>Purpose</b></td>
</tr>

<tr>
<td>settings.gradle</td>
<td>Defines which modules are included in the build</td>
</tr>

<tr>
<td>build.gradle (Project-level)</td>
<td>Contains build configurations applied to all modules</td>
</tr>

<tr>
<td>build.gradle (Module-level)</td>
<td>Contains build configurations specific to each module</td>
</tr>

<tr>
<td>gradle.properties</td>
<td>Contains project-wide gradle settings</td>
</tr>

<tr>
<td>AndroidManifest.xml</td>
<td>Defines essential app information required during build</td>
</tr>
</table
</body>
</html>

## Build Process Flow
The build process transforms your project from source code to an installable Android package (APK) through several distinct phases.
![image](https://github.com/user-attachments/assets/532a2356-2cb5-4358-8b35-d8cf12a77b09)
### Android Build Process Phases
### 1. Compilation Phase
During this phase, the Java or Kotlin compiler converts your source code into DEX (Dalvik Executable) bytecode that can run on Android devices.
### 2. Resource Processing Phase
The Android Asset Packaging Tool (AAPT2) processes and compiles resources into a format that can be efficiently accessed at runtime:
* Compiles resources into a binary format
* Generates the R.java file with resource IDs
* Creates resource tables for different configurations
### 3. DEX Conversion Phase
The Java bytecode from compiled source classes and libraries is converted into DEX files, which contain bytecode that runs on the Android Runtime (ART).
### 4. APK Packaging Phase
All compiled code, processed resources, and assets are packaged into an Android Package (APK) file.
### 5. APK Signing Phase
The APK is signed using the keystore configured in the build process:
* Debug builds use an automatically generated debug key
* Release builds require a specified signing configuration
### 6. Optimization Phase
The final APK is optimized using the zipalign tool, which aligns uncompressed data on 4-byte boundaries to improve runtime memory usage and performance.

## Build Types and Variants
Build variants allow you to create different versions of your application from a single codebase. The Template project contains <b>dev</b> and <b>prod</b> versions, the example below contains <b>free</b> and <b>paid</b> as an example
![image](https://github.com/user-attachments/assets/6f284f4f-34d2-498c-9480-846664678b2f)
### Build Variant Generation