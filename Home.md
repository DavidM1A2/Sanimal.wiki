# Welcome to the Scientific Animal Image Analysis (SANIMAL) wiki!

## Sanimal Phase 1

The current product is fully functional and can be used to import, tag, upload, and query camera trap image data. 

## Sanimal Phase 2

The second phase of Sanimal is under development, but here's some of the planned features.

### Dynamic Metadata Model

Currently Sanimal uses a static metadata model for locations, and mostly static metadata for species. A location is defined by an elevation, latitude, longitude, name, and site code. These do not change from image to image but are purely static. A species is defined by a name and scientific name which also do not change from image to image. The actual amount of a given species in a specific image is dynamic, because it may change from one picture to the next. As many testers pointed out, certain projects may have additional dynamic species and location metadata requirements outside of species count. For species, these may include stripe count, gender, animal ID, and many more. For locations, additional metadata may come in the form of weather or environmental conditions such as raining versus not raining, river flowing versus dry, or grass height. These additional metadata fields would be optional key-value pairs used by specific projects.

### Machine Learning

Millions of unsorted images already exist sitting on hard drives just waiting to be processed by humans using Sanimal. Unfortunately, this process takes hundreds of man hours, and that’s where machine learning comes in. Machine learning algorithms can take existing tagged images as input and then estimate what species are present in untagged images. This would significantly improve the user experience, since users would upload a set of untagged images, and then be asked to verify some small subset of the images that the machine learning algorithm was uncertain of.

### More Image File Formats and Videos

The majority of camera traps are configured to take JPG images, however, cameras are also often configured to take short 10 second videos or take images in other formats such as PNG. Sanimal currently does not support other image formats because they store metadata in a different way. The software also does not support video, even though JavaFX supports videos in almost the same way as images. This would make implementation quite easy, but adding metadata to videos would be a more challenging task. 

### Map Interactivity

The map present in Sanimal can be useful for debugging location and camera positions but can be significantly improved upon. One suggestion was to add a video-like timeline on the bottom. A user would then perform an image query and get a list of results. The timeline would then visualize when the images were taken, with the first image on the far left, and the last image on the far right. The user would then use video-like controls to play through the data in day-by-day increments. When an image is hit on the timeline, a location marker would display the species seen and relevant metadata. This would be useful in tracking animal patterns, for example if a puma was photographed on one camera, then two hours later at a second camera close by, one can assume the puma walked from the first to the second camera. The map could respond by drawing an arrow with the estimated chance that the puma did in fact walk from camera 1 to camera 2 and that it wasn’t just a different puma. This map interactivity would be very useful to visually analyze the movements of species over the photographed area. 

### Revamped Species and Locations Workflow

One major flaw inherent in the Sanimal user interface is that species and location lists are stored on a “per-user” basis, meaning each user has their own personal customizable list of species and locations. This can lead to user error, and in the case of machine learning can throw off the algorithm significantly. Different users may mistype the name of a species, and then images with the same species are tagged with different names such as: Rabbit, Rabitt, Rabt, Rabit, etc. The solution to this problem is to store location and species on a “per-project” or “per-collection” basis. This means project administrators would specify a list of species and locations for their image collection which could be modified if new species were discovered or locations photographed. Users of the collection would import images and specify which collection they would like to upload them to. The possible species and location lists would then be pulled from the collection and made unmodifiable. The advantage of this system is that the project administrator would have complete control over all species and locations reducing the chance of errors. 
<br><br>
The way to make this change is using 4 additional JSON files inside of the `/Collections/<collection-uuid>/ `directory. These would include:
<br>`- species.json`
<br>`- speciesRestricted.json`
<br>`- locations.json`
<br>`- locationsRestricted.json`
<br>A new permission would be added to a collection called "Restricted Access" or something similar. A user with restricted access would only be able to read `speciesRestricted.json` and `locationsRestricted.json`. A user without restricted access would be able to read all 4 files.
<br><br>
The restricted version of a file would have all confidential information removed while retaining any public basic information. Images would then be tagged with metadata referencing these files such as `species: 6` meaning the species with id 6 is present in this image. The species details for id 6 would then be looked up in `species.json` or `speciesRestricted.json`. The disadvantage of this system is that queries would be significantly more complicated, because queries such as "all images within 10km of `latitude/longitude`" would require an extra lookup or post-processing.