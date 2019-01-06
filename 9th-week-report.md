## What's done this week

1. Some GUI tweeks
2. Big improvement in Fuzzy c means algorithm - now is even faster than Kmeans algorithm
3. Operators and iterators in class Image improved
4. Formula for RGB to YCrCb color conversion changed (it is not that the wrong formula was used, but this one is used specially for JPEG compression)
5. Algorithm for image negative implemented (vastly used for improvement of medical images)
6. An algorithm for fuzzy image enhancement (according to scientific paper) implemented - the output varies from image to image
7. Vast research on JPEG (still not enough for the implementation)
8. Read plenty of scientific papers on fuzzy image enhancement
9. Readme updated

## Plan for the next week

* Improve the existing algorithm for fuzzy image enhancement
* Add new ones
* Finish JPEG compression

## Current output

GUI looks like this:
![GUI](https://github.com/MATF-RS19/RS029-image-processing/blob/master/screenshots/screenshot_6.01.2019.jpg)

Original image:
![Lung scanner](https://github.com/MATF-RS19/RS029-image-processing/blob/master/images/poumons.jpg)

Image negative:
![Image negative output](https://github.com/MATF-RS19/RS029-image-processing/blob/master/outputs/negative.jpg)

Original image:
![Original image - drawing of storm trooper](https://github.com/MATF-RS19/RS029-image-processing/blob/master/images/storm_trooper.jpg)

After the fuzzy enhancement algorithm:
![Output of the fuzzy image enhancement](https://github.com/MATF-RS19/RS029-image-processing/blob/master/outputs/fuzzy_enhancement.jpg)