[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Reference](../)

  *     * Online Apps
      * [Apps Embedding](../GeoGebra_Apps_Embedding/)
      * [Embedding as Iframe](./)
      * [Apps Parameters](../GeoGebra_App_Parameters/)
        * [Toolbar Definition](../Toolbar/)
      * [Apps API](../GeoGebra_Apps_API/)
    * Desktop Apps
      * [Installation](../GeoGebra_Installation/)
      * [Mass Installation](../GeoGebra_Mass_Installation/)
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
  * Online Apps
  * [Embedding as Iframe](./)



[Edit this Page](https://github.com/geogebra/integration/edit/main/reference/modules/ROOT/pages/Material_Embedding_\(Iframe\).adoc)

# Material Embedding (Iframe)

This article describes how to easily embed GeoGebra materials in your website.

__ |  In case you need extra customization, JavaScript API or offline support, please see [Math Apps Embedding](../GeoGebra_Apps_Embedding/).  
---|---  
  
To get the iframe code for a material, open the material, click the ![Menu-file-share.svg](../_images/16px-Menu-file-share.svg.png) Share icon and then select Embed. You will get a code similar to this:
    
    
    <iframe scrolling="no"
    src="https://www.geogebra.org/material/iframe/id/23587/width/1600/height/715/border/888888/rc/false/ai/false/sdz/false/smb/false/stb/false/stbh/true/ld/false/sri/false"
    width="1600px"
    height="715px"
    style="border:0px;" allowfullscreen>
    </iframe>

The language of the GeoGebra user interface (toolbar, menu, …​) is set to the browser's language.

Description | Code | Example  
---|---|---  
Enable Right Click, Zooming and Keyboard Editing | rc | /rc/true  
Show Input Bar | ai | /ai/true  
Enable Shift-Drag & Zoom | sdz | /sdz/true  
Show Menu Bar | smb | /smb/true  
Show Toolbar | stb | /stb/true  
Show Toolbar Help | stbh | /stbh/true  
Allow label dragging | ld | /ld/true  
Show reset icon (top-right) | sri | /sri/true  
Show play button that starts the construction | ctl | /ctl/true  
Show full-screen button. Make sure you also add **allowfullscreen** to the iframe tag | sfsb | /sfsb/true  
Show zoom buttons | szb | /szb/true  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
