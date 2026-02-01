[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Reference](../)

  *     * Online Apps
      * [Apps Embedding](./)
      * [Embedding as Iframe](../Material_Embedding_\(Iframe\)/)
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
  * [Apps Embedding](./)



[Edit this Page](https://github.com/geogebra/integration/edit/main/reference/modules/ROOT/pages/GeoGebra_Apps_Embedding.adoc)

# GeoGebra Apps Embedding

This page describes how to embed GeoGebra Apps into your website. For more information on how to interact with embedded apps, please see [GeoGebra Apps API](../GeoGebra_Apps_API/).

## Quick Start

In order to embed GeoGebra apps into your page, you need to add the following three parts:

1 Make sure you have this in the `<head>` section to make sure scaling works correctly (eg on mobile browsers) and that Unicode works
    
    
    <meta name=viewport content="width=device-width,initial-scale=1">
    <meta charset="utf-8"/>

2 The javascript library deployggb.js needs to be included with this tag:
    
    
    <script src="https://www.geogebra.org/apps/deployggb.js"></script>

3 Create an element for the GeoGebra app on your page:
    
    
    <div id="ggb-element"></div>

4 Configure and insert the app:
    
    
    <script>
        var params = {"appName": "graphing", "width": 800, "height": 600, "showToolBar": true, "showAlgebraInput": true, "showMenuBar": true };
        var applet = new GGBApplet(params, true);
        window.addEventListener("load", function() {
            applet.inject('ggb-element');
        });
    </script>

Simply change the `appName` parameter from `graphing` to `geometry` or `3d` to get one of our other apps. To load an activity you can use eg `"material_id":"RHYH3UQ8"` or `"filename":"myFile.ggb"` and you can customize our apps further by using various [GeoGebra App Parameters](../GeoGebra_App_Parameters/).

## Tutorial

Please see here for a longer tutorial which explains the different embedding options: <https://www.geogebra.org/m/sehv2qc9>

## Live Examples

The following examples and their html source code show how to use GeoGebra apps either embedded in your page or in popup dialogs:

  * [GeoGebra Calculators embedded](https://geogebra.github.io/integration/example-graphing.html)

  * [GeoGebra Calculators popup](https://geogebra.github.io/integration/example-popup.html)




## GeoGebra Apps API

The following examples show how you can interact with embedded apps through the [GeoGebra Apps API](../GeoGebra_Apps_API/):

  * [Showing & hiding objects with buttons](https://geogebra.github.io/integration/example-api.html)

  * [Saving & loading state](https://geogebra.github.io/integration/example-api-save-state.html)

  * [Listening to update, add, remove events](https://geogebra.github.io/integration/example-api-listeners.html)




## Offline and Self-Hosted Solution

We suggest you to use the GeoGebra Apps from our global and super-fast server network www.geogebra.org as shown above, but in case you prefer to host and update the GeoGebra apps yourself, you can [download our GeoGebra Math Apps Bundle](https://download.geogebra.org/package/geogebra-math-apps-bundle) The embed codes are almost the same as above, with two differences: the tag for including deployggb.js needs to be changed to
    
    
        <script src="GeoGebra/deployggb.js"></script>

and you need to include the following line before the inject() call:
    
    
        applet.setHTML5Codebase('GeoGebra/HTML5/5.0/web3d/');

Alternatively if you just need to fix to a specific version then you can still use the CDN like this (don't change the `5.0.` just the `498`)
    
    
        applet.setHTML5Codebase("https://www.geogebra.org/apps/5.0.498.0/web3d");

For technical reasons, you need to use `5.2` not `5.0` after version 804 eg
    
    
        applet.setHTML5Codebase("https://www.geogebra.org/apps/5.2.804.0/web3d");

## Adjusting embedded apps appearance

This feature is currently available only for GeoGebra Notes. To change the colors of the UI elements, you can set some CSS variables
    
    
    <style>
    body {
      --ggb-primary-color: #ee0290; /* used for most UI elements, including the toolbar header and buttons */
      --ggb-primary-variant-color: #880061; /* used for floating buttons on hover */
      --ggb-dark-color: #880061; /* used for highlighted text in dialogs */
      --ggb-light-color: #f186c0; /* used for progress bar */
    }
    </style>

## Speed up loading time with a service worker

You can speed up loading of the GeoGebra library by using a service worker. To use a service worker you should set a specific version of GeoGebra using `setHTML5Codebase()`.

To install the service worker, first you have to include the _sworker-locked.js_ file under your domain (e.g. _www.example.com/path/sworker-locked.js_). The service worker file can be found under the _GeoGebra/HTML5/5.0/web3d/_ folder in the _GeoGebra Math Apps Bundle_.

Next, include the following snippet on the page where GeoGebra is loaded. Please change the path to the service worker. You can also set the appletLocation variable to enable the worker only in a specific folder (or leave it as '/' to use it on all pages of your domain):
    
    
       var serviceWorkerPath = '/sworker-locked.js'
       var appletLocation = '/'
    
       function isServiceWorkerSupported() {
           return 'serviceWorker' in navigator && location.protocol === "https:";
       }
    
       function installServiceWorker() {
           if (navigator.serviceWorker.controller) {
               console.log("Service worker is already controlling the page.");
           } else {
               navigator.serviceWorker.register(serviceWorkerPath, {
                   scope: appletLocation
               });
           }
       }
    
       if (isServiceWorkerSupported()) {
           window.addEventListener('load', function() {
               installServiceWorker()
           });
       } else {
           console.log("Service workers are not supported.");
       }

With this installed, when a user opens the page where the service worker is enabled, the application scripts get downloaded and cached by the service worker. This way, the next time that same user visits the page, the scripts are loaded from the cache instead of downloading them again from the servers.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
