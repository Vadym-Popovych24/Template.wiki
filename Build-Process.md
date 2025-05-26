## Purpose and Scope

This document describes the Android build process implemented in the Template repository. It explains how source code is transformed into a final APK (Android Package), covering the build configuration files, build phases, and customization options. For information about the overall component structure of an Android application, see [Component Structure](https://github.com/Vadym-Popovych24/Template/wiki/Component-Structure), and for resource organization details, see [Resource Organization](https://github.com/Vadym-Popovych24/Template/wiki/Resource-Organization).

## Build Configuration Files
The Android build system is based on Gradle and uses several configuration files to define how the application is built.
## Key Build Configuration Files
![image](https://github.com/user-attachments/assets/317a4774-de4d-4486-8c26-2d51f67854b3)
### Build Configuration File Hierarchy

In a standard Android project template, the following configuration files control the build process:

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
</table>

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
Build variants allow you to create different versions of your application from a single codebase. The Template project contains <b>dev</b> and <b>prod</b> versions, the example below contains <b>free</b> and <b>paid</b> as an example.
![image](https://github.com/user-attachments/assets/6f284f4f-34d2-498c-9480-846664678b2f)
### Build Variant Generation

## Build Types
Build types define certain build properties, typically differentiating between development and distribution builds.

Common build types:

<table>
<tr>
<td><b>Build Type</b></td>
<td><b>Purpose</b></td>
<td><b>Typical Settings</b></td>
</tr>

<tr>
<td>debug</td>
<td>Development builds</td>
<td>Debugging enabled, no obfuscation, signed with debug key</td>
</tr>

<tr>
<td>release</td>
<td>Production builds</td>
<td>Debugging disabled, obfuscation enabled, requires specified signing config</td>
</tr>

</table>

In a module's <b>build.gradle</b> file, build types would typically be defined as:

```
android {
    buildTypes {
        debug {
            // Debug-specific configuration
            debuggable true
            minifyEnabled false
        }
        
        release {
            // Release-specific configuration
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```
## Product Flavors
Product flavors define different versions of your application that you might want to release to users, such as free and paid versions.

In a module's build.gradle file, product flavors could be defined as:
```
android {
    flavorDimensions "monetization"
    
    productFlavors {
        free {
            dimension "monetization"
            // Free version configuration
        }
        
        paid {
            dimension "monetization"
            // Paid version configuration
        }
    }
}
```

## Gradle Tasks
The build process is executed through Gradle tasks, which can be run from the command line or through Android Studio.
![image](https://github.com/user-attachments/assets/070616a7-f111-415f-afd6-749e84033c95)
### Common Gradle Tasks

Common Gradle tasks include:

<table>
<tr>
<th>Task</th>
<th>Description</th>
</tr>

<tr>
<td><b>./gradlew build</b></td>
<td>Builds all build variants</td>
</tr>

<tr>
<td><b>./gradlew clean</b></td>
<td>Deletes all build directories</td>
</tr>

<tr>
<td><b>./gradlew assembleDebug</b></td>
<td>Assembles the debug APK</td>
</tr>

<tr>
<td><b>./gradlew assembleRelease</b></td>
<td>Assembles the release APK</td>
</tr>

<tr>
<td><b>./gradlew installDebug</b></td>
<td>Builds and installs the debug APK on a connected device</td>
</tr>

<tr>
<td><b>./gradlew test</b></td>
<td>Runs unit tests</td>
</tr>

<tr>
<td><b>./gradlew connectedAndroidTest</b></td>
<td>Runs instrumented tests on a connected device</td>
</tr>

</table>

## Custom Build Configuration
The Template repository likely provides a foundation for customizing the build process to meet specific project requirements.

### Common Customizations
![image](https://github.com/user-attachments/assets/babb267e-47a2-487e-86a3-a159d6726c1b)
### Build Customization Options

Common customizations include:

<b>1. Application version management</b>
```
android {
    defaultConfig {
        versionCode 1
        versionName "1.0.0"
    }
}
```
<b>2. Custom signing configurations</b>
```
android {
    signingConfigs {
        release {
            storeFile file("release.keystore")
            storePassword "password"
            keyAlias "alias"
            keyPassword "password"
        }
    }
}
```
<b>3. Custom Gradle tasks</b>
```
task copyAssets(type: Copy) {
    from 'src/main/assets'
    into 'build/intermediates/assets'
}

preBuild.dependsOn(copyAssets)
```

## Continuous Integration Considerations
When using this Template in a CI/CD environment, you may need to configure additional build settings.
<table>
<tr>
<th>Consideration</th>
<th>Implementation</th>
</tr>

<tr>
<td>Automated Versioning</td>
<td>Use build number from CI system for <b>versionCode</b></td>
</tr>

<tr>
<td>Secret Management</td>
<td>Store signing keys securely in CI environment variables</td>
</tr>

<tr>
<td>Build Caching</td>
<td>Configure Gradle build cache to speed up builds</td>
</tr>

<tr>
<td>Parallel Execution</td>
<td>Enable parallel execution with <b>org.gradle.parallel=true</b></td>
</tr>

<tr>
<td>Test Automation</td>
<td>Configure test execution and reporting</td>
</tr>

</table>

## Conclusion
The build process within the Template repository follows the standard Android build system patterns based on Gradle. While the provided repository contains minimal configuration as shown in the README.md, the documentation above outlines the expected build process that would be implemented in this template and can be customized for specific project needs.