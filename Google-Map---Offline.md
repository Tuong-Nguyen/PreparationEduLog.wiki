It seems that Google does not allow us to download the map for offline usage.

One possible way is to use TileProvider but we need to build them for usage:
https://stackoverflow.com/questions/14784841/tileprovider-using-local-tiles  
https://stackoverflow.com/questions/39203151/how-to-show-google-map-offline  

https://stackoverflow.com/questions/16056156/using-the-android-google-maps-api-v2-as-a-viewer-of-offline-tiles-is-it-possibl

* Cache google 
https://stackoverflow.com/questions/26772990/can-we-cache-google-map-programatically

* [osmdroid](https://github.com/osmdroid/osmdroid) 

osmdroid is a (almost) full/free replacement for Android's MapView (v1 API) class. It also includes a modular tile provider system with support for numerous online and offline tile sources and overlay support with built-in overlays for plotting icons, tracking location, and drawing shapes.

But don't worry! Google Maps automatically cache map images at each zoom levels of visited location for offline usage. If there are no internet connection, those images will be use so that we can not see the differences.

If we go to a position which wasn't visit before, a blank portion will be displayed instead. To avoid that, we can download tiles from Google service, ex: http://mt1.google.com/vt/lyrs=m&x=1325&y=3143&z=13, and determine which tiles will be used by applying the technique as being discussed here: https://developers.google.com/maps/documentation/javascript/maptypes#WorldCoordinates