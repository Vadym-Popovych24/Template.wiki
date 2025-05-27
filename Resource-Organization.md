This document describes how resources are organized in the Android application template. Understanding resource organization is essential for effective Android development as it provides a structured way to manage various app assets including layouts, strings, drawables, and other resources.

For information about the overall architecture, see [Architecture](https://github.com/Vadym-Popovych24/Template/wiki/Architecture). For details about the build process that compiles these resources, see [Build Process](https://github.com/Vadym-Popovych24/Template/wiki/Build-Process).

## Resource Directory Structure
Android resources are organized in a structured directory hierarchy under the res directory. Each resource type has its own dedicated subdirectory.

### Resource Directory Hierarchy
![image](https://github.com/user-attachments/assets/4011972e-1d8c-41d1-a69f-28160092dee8)

## Resource Types and Functions
Android resources are categorized into different types, each stored in its respective directory:

<table>
<tr>
<td><b>Resource Type</b></td>
<td><b>Directory</b></td>
<td><b>Description</b></td>
<td><b>Example Files</b></td>
</tr>

<tr>
<td>Layout</td>
<td>layout/</td>
<td>XML files that define the user interface</td>
<td>activity_main.xml, fragment_profile.xml</td>
</tr>

<tr>
<td>Drawable</td>
<td>drawable/</td>
<td>Image files and XML drawable definitions</td>
<td>background.png, button_selector.xml</td>
</tr>

<tr>
<td>Values</td>
<td>values/</td>
<td>XML files containing simple values</td>
<td>strings.xml, colors.xml, styles.xml</td>
</tr>

<tr>
<td>Mipmap</td>
<td>mipmap/</td>
<td>Launcher icons at different densities</td>
<td>ic_launcher.png</td>
</tr>

<tr>
<td>Menu</td>
<td>menu/</td>
<td>XML files defining application menus</td>
<td>main_menu.xml</td>
</tr>

<tr>
<td>Raw</td>
<td>raw/</td>
<td>Raw files saved in their raw form</td>
<td>video.mp4, audio.mp3</td>
</tr>

<tr>
<td>XML</td>
<td>xml/</td>
<td>Arbitrary XML files to be read at runtime</td>
<td>network_security_config.xml</td>
</tr>

<tr>
<td>Animator</td>
<td>animator/</td>
<td>XML files defining property animations</td>
<td>fade_in.xml</td>
</tr>

<tr>
<td>Animation</td>
<td>anim/</td>
<td>XML files defining tween animations</td>
<td>slide_in.xml</td>
</tr>

<tr>
<td>Font</td>
<td>font/</td>
<td>Font files</td>
<td>roboto.ttf</td>
</tr>

</table>

## Resource Naming Conventions
The template follows standard Android naming conventions for resources to ensure consistency and readability.
### Layout Naming Convention
![image](https://github.com/user-attachments/assets/085e1973-96d1-48b1-acb6-356051f39a93)

Layout naming pattern: type_description.xml
* <b>activity_</b>: Layouts for activities
* <b>fragment_</b>: Layouts for fragments
* <b>item_</b>: Layouts for items in lists/recycler views
* <b>view_</b>: Layouts for custom views
* <b>dialog_</b>: Layouts for dialogs
* <b>layout_</b>: Reusable layouts (to be included)

## Drawable Naming Convention
![image](https://github.com/user-attachments/assets/d86bbe8d-fea7-41ec-b7cd-387b6df6bb02)

Drawable naming pattern: type_description.extension
* <b>ic_</b>: Icons
* <b>bg_</b>: Backgrounds
* <b>divider_</b>: Dividers
* <b>btn_</b>: Button graphics
* <b>selector_</b>: State selectors

## Resource Qualifiers
Android supports different resource configurations based on device characteristics using resource qualifiers. This allows for automatic resource selection based on the device's configuration.

### Resource Configuration Directories
![image](https://github.com/user-attachments/assets/e4dec8d4-d83e-4956-aafe-d0274d4bb95b)

Common resource qualifiers include:
<table>
<tr>
<td><b>Qualifier Type</b></td>
<td><b>Examples</b></td>
<td><b>Description</b></td>
</tr>

<tr>
<td>Screen density</td>
<td>hdpi, xhdpi, xxhdpi</td>
<td>Different screen densities</td>
</tr>

<tr>
<td>Language</td>
<td>en, fr, de</td>
<td>Language localization</td>
</tr>

<tr>
<td>Screen size</td>
<td>small, normal, large, xlarge</td>
<td>Different screen sizes</td>
</tr>

<tr>
<td>Screen orientation</td>
<td>port, land</td>
<td>Portrait or landscape orientation</td>
</tr>

<tr>
<td>API Level</td>
<td>v21, v23</td>
<td>Specific Android API levels</td>
</tr>

<tr>
<td>Night mode</td>
<td>night</td>
<td>Dark theme resources</td>
</tr>

</table>

## Resource Access Mechanism
Resources are accessed in code and XML through Android's resource reference system. This diagram illustrates how resources are referenced and used:

### Resource Reference System
Resources are accessed in code through the automatically generated R class:
``` kotlin
// In Java/Kotlin code
setContentView(R.layout.activity_main);
textView.setText(R.string.hello_world);
imageView.setImageResource(R.drawable.ic_launcher);
```
In XML, resources are referenced using the @ notation:
``` xml
<!-- In XML files -->
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/hello_world" />
```

## Resource File Structures
Different resource files have specific structures. Here are examples of common resource file formats:
### strings.xml Structure
``` xml
<resources>
    <string name="app_name">Template App</string>
    <string name="welcome_message">Welcome to the app!</string>
    
    <!-- String arrays -->
    <string-array name="planets_array">
        <item>Mercury</item>
        <item>Venus</item>
        <item>Earth</item>
    </string-array>
    
    <!-- Plurals -->
    <plurals name="numberOfSongs">
        <item quantity="one">1 song found</item>
        <item quantity="other">%d songs found</item>
    </plurals>
</resources>
```

### colors.xml Structure
``` xml
<resources>
    <color name="primary">#6200EE</color>
    <color name="primary_dark">#3700B3</color>
    <color name="accent">#03DAC6</color>
    <color name="background">#FFFFFF</color>
    <color name="text_primary">#212121</color>
</resources>
```

### dimens.xml Structure
``` xml
<resources>
    <dimen name="activity_horizontal_margin">16dp</dimen>
    <dimen name="activity_vertical_margin">16dp</dimen>
    <dimen name="text_size_small">12sp</dimen>
    <dimen name="text_size_medium">16sp</dimen>
    <dimen name="text_size_large">20sp</dimen>
</resources>
```
### Resource Selection Algorithm
The following diagram illustrates how Android selects the appropriate resources at runtime:
### Resource Resolution Process
![image](https://github.com/user-attachments/assets/456d386e-42b0-497d-95a6-15dbef7b520a)

Android follows a specific algorithm to select resources:
1. Filter out resources that don't match the current device configuration
2. Choose the most specific matching resource configuration
3. Follow configuration-specific priority rules for resolution

## Relationship Between Resources and Components
Resources interact with other application components as shown in this diagram:
### Component Resource Interaction
![image](https://github.com/user-attachments/assets/7b9ba3a7-0f41-454b-9be5-e15d7bdd80af)
This diagram shows how different resource types are connected to the components that use them, bridging the gap between resource files and code entities.

## Resource Best Practices
The template follows these resource organization best practices:
1. <b>Consistent Naming</b>: Use consistent prefixes and descriptive names for all resources
2. <b>Resource Externalization</b>: Keep hardcoded values out of code by storing them in appropriate resource files
3. <b>Density Support</b>: Provide images for different screen densities (hdpi, xhdpi, xxhdpi, etc.)
4. <b>Localization Ready</b>: Externalize strings for easy translation into other languages
5. <b>Theme and Style Use</b>: Use styles and themes for consistent UI appearance across the app
6. <b>Layout Optimization</b>: Avoid deeply nested layouts for better performance
7. <b>Resource Reuse</b>: Create reusable resources whenever possible to maintain consistency

## Summary
The Android resource organization system provides a structured way to manage app assets while supporting different device configurations. By following resource naming conventions and organizational best practices, the template ensures that applications are maintainable, localizable, and provide a consistent user experience across different devices.

For information on how to use this template to start your own Android application development, see [Getting Started](https://github.com/Vadym-Popovych24/Template/wiki/Getting-Started).