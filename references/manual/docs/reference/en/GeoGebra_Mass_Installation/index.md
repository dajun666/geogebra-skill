[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Reference](../)

  *     * Online Apps
      * [Apps Embedding](../GeoGebra_Apps_Embedding/)
      * [Embedding as Iframe](../Material_Embedding_\(Iframe\)/)
      * [Apps Parameters](../GeoGebra_App_Parameters/)
        * [Toolbar Definition](../Toolbar/)
      * [Apps API](../GeoGebra_Apps_API/)
    * Desktop Apps
      * [Installation](../GeoGebra_Installation/)
      * [Mass Installation](./)
      * [CLI arguments (Classic 5)](../Command_Line_Arguments/)
    * Mobile Apps
      * iOS
        * [Managed App Configuration](../ios/Managed_App_Config/)
    * File Format
      * [About .ggb, .ggt, .ggs](../File_Format/)
      * [XML format](../XML/)



Reference

  * [Manual](../../../manual/en/)

  * [Reference](../)




[](../../../manual/en/)

  * [Reference](../)
  * Desktop Apps
  * [Mass Installation](./)



[Edit this Page](https://github.com/geogebra/integration/edit/main/reference/modules/ROOT/pages/GeoGebra_Mass_Installation.adoc)

# GeoGebra Mass Installation

This page describes how a system administrator can install GeoGebra on many devices at once. For installations on a single machine, see [GeoGebra Installation](../GeoGebra_Installation/). Please note that all our installers are subject to the [GeoGebra non-commercial license](http://www.geogebra.org/license).

## Chrome OS

If you are in one of the countries supported by Google Play for Education, you should be able to install our app via [Google Play for Education](https://play.google.com/edu/landing).

In other countries you may need to install the [Chrome App](https://chrome.google.com/webstore/detail/geogebra/bnbaboaihhkjoaolfnfoablhllahjnee?hl=en) manually.

## GeoGebra Desktop Software

### Windows

To install GeoGebra Desktop on many Windows computers in a network:

  * download the .msi installer of [GeoGebra 6](https://download.geogebra.org/package/win-msi6) or [GeoGebra Classic 5](https://download.geogebra.org/package/win-msi) to a network folder being accessible from all workstations, e.g. `\\INSTALL\GeoGebra\`.

  * GeoGebra 6 includes `GeoGebra.exe` (Classic 6), `GeoGebraCalculator.exe` (GeoGebra Calculator Suite), `GeoGebraCAS.exe`, `GeoGebraGeometry.exe` and `GeoGebraGraphing.exe`

  * install GeoGebra silently on each workstation: `msiexec /i \\INSTALL\GeoGebra\GeoGebra-Windows-Installer-6-0-389-0.msi ALLUSERS=2 /qn`. You may want to put this command into a batch file to save time for typing. It may also be convenient to use remote command execution by using the [PsExec utility](https://technet.microsoft.com/en-us/sysinternals/bb897553.aspx) to install GeoGebra on all devices.




Note that GeoGebra Classic 5 will be automatically updating minor new versions (e.g. 5.0.3 to 5.0.4) by downloading the new version into the user’s **Application Data** folder and then using it after the next restart of the software. So, you will only need to do a new installation when you want to switch to a new major version (e.g. from 5.0 to 5.2).

Mass installations of GeoGebra Classic 6 will not update automatically.

## GeoGebra Tablet and Phone Apps

Please see instructions below for individual platforms.

iOS
    

you should be able to install the [iPad app](https://itunes.apple.com/us/app/geogebra/id687678494?mt=8) on mutliple devices using [Apple Configurator](https://itunes.apple.com/en/app/apple-configurator/id434433123?mt=12) or similar mobile device management tools.

Android
    

Please download one of the APKs from [GeoGebra Installation](../GeoGebra_Installation/)

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
