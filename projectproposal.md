# Project-1 Proposal
## Why This application??

It's a fun app Many times we are curious about what atmosphere suits best with the existing picture, with this Application we can suggest the atmospheric picture with respect to the user uploaded photos or photos from Facebook. The uploaded photo is stored in google cloud storage and then by using the Cloud Vision API we can Detect image properties.

## Workflow:
1. User can upload photos from Facebook or from computer
2. Then it will check whether the image is present in the cloud database. if it is not present then it will send to the Google cloud.
3. Google Cloud Vision API will process that image and generate image properties(dominant colour).
4. Result page displays the image with another suitable atmospheric image (depends on dominant colour).
# UI Mockup
### 1. upload photos from a computer or Facebook.
![](https://user-images.githubusercontent.com/43845694/117021665-655edc00-acac-11eb-9dc1-aacf41926238.png)

2. Displays the image with another suitable atmospheric image (depends on dominant colour).
![](https://user-images.githubusercontent.com/43845694/117021673-68f26300-acac-11eb-97dd-b593323f3530.png)