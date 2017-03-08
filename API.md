# GrowApp server API

This API description documents only the publicly accessible functions. Many functions such as for uploading, updating or editing require a device id or user credentials. For these (private) functions, please refer to file photoserver.js.

***

##/getphotos##
HTTP request

###Request Type###
http GET

###Query Parameters:###
**hashtags** (optional)  
Provide a comma seperated list of hashtags to this parameter to select those photo locations where at least one of the photos has at least one of the hashtags in its description

###Response###
Returns a JSON list of public viewable photos on the server formatted as GeoJSON featurecollection.

Every photo has the following attributes:

Point coordinate (longitude, latitude, WGS84), of the camera location where the photo was taken
**id**: unique numeric id of the photo  
**filename**: the filename including extension of the photo. When the file extension is 'gif', the file an animation built from multiple photo's at the same location. The original static photo can be obtained by replacing the '.gif' extension with '.jpg'  
**isroot**: boolean, if true, the picture is the first picture of a picture animation set  
**accuracy**: a measure for the accuracy of the photo location, smaller is better  
**time**: date and time when the photo was added to the server  
**width**: width of the full resolution photo in pixels  
**height**: height of the full resolution photo in pixels  
**description**: text, user defined description for the photo  
**tags**: array of key value pairs. keys can be numeric. Keys and their purpose are defined on the server, see /taglist

###examples###
Get all photos https://phenology.geodan.nl/photoserver/getphotos  
Get photos with one of hashtags #wur or #agri https://phenology.geodan.nl/photoserver/getphotos?hashtags=%23wur,%23agri

***


##/uploads/filename##
HTTP Request

###Request Type###
http GET

###Response###
Returns a photo or animation indicated by 'filename'. Filenames can be obtained by a request to /getphotos. If the filename extension is '.gif', the resulting image will be an animation of all photos taken at the same location. If the '.gif' extension is replaced by '.jpg', the first static photo is returned.

###example###
https://phenology.geodan.nl/uploads/fd55236bc1d9f8ab13d53204fa908dd4.gif
See also /uploads/medium/filename and /uploads/small/filename

***
##/uploads/[small|medium]/filename##
HTTP Request

###Request Type###
http GET

###Response###
Returns a small (shortest side 200 pixels) or medium (shortest side 640 pixels) photo indicated by 'filename'. Filenames can be obtained by a request to /getphotos. 

###example###
https://phenology.geodan.nl/uploads/small/fd55236bc1d9f8ab13d53204fa908dd4.jpg
https://phenology.geodan.nl/uploads/medium/fd55236bc1d9f8ab13d53204fa908dd4.jpg
See also /uploads/filename for full resolution photos


