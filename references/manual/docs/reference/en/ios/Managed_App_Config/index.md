[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Reference](../../)

  *     * Online Apps
      * [Apps Embedding](../../GeoGebra_Apps_Embedding/)
      * [Embedding as Iframe](../../Material_Embedding_\(Iframe\)/)
      * [Apps Parameters](../../GeoGebra_App_Parameters/)
        * [Toolbar Definition](../../Toolbar/)
      * [Apps API](../../GeoGebra_Apps_API/)
    * Desktop Apps
      * [Installation](../../GeoGebra_Installation/)
      * [Mass Installation](../../GeoGebra_Mass_Installation/)
      * [CLI arguments (Classic 5)](../../Command_Line_Arguments/)
    * Mobile Apps
      * iOS
        * [Managed App Configuration](./)
    * File Format
      * [About .ggb, .ggt, .ggs](../../File_Format/)
      * [XML format](../../XML/)



Reference

  * [Manual](../../../../manual/en/)

  * [Reference](../../)




[](../../../../manual/en/)

  * [Reference](../../)
  * Mobile Apps
  * iOS
  * [Managed App Configuration](./)



[Edit this Page](https://github.com/geogebra/integration/edit/main/reference/modules/ROOT/pages/ios/Managed_App_Config.adoc)

# Managed App Config

Managed App Configs enable IT administrators to set up exam mode on iOS devices.

Download our [specfile](../../_attachments/appconfig_specfile.xml) and use [Jamf AppConfig Generator](https://generator.appconfig.jamfresearch.com/generator) to generate an App Config plist file. You can then use this plist file in your preferred MDM solution to configure an exam mode. (e.g. [Jamf](https://developer.jamf.com))

## App Config specification

Key | Description | Default value  
---|---|---  
StudentName | Student Name | cn (complete name)  
DeviceSerialNumber | Device Serial Number | serialNumber  
SecretKey | Key that can be used to identify the current exam. |   
ExamMode | Exam Mode | generic  
  
## Resources

[AppConfig Community](https://www.appconfig.org)

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
