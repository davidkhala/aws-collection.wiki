# Rekognition
## Custom Moderation
With Amazon Rekognition Custom Moderation, you can enhance the accuracy of the **moderation deep learning model**. 
- You can train a custom adapter with as few as 20 annotated images and achieve enhanced accuracy for image analysis tasks
- No infrastructure management, hardware-specific implementation, or machine learning expertise is required.

## Video

## Pricing
### Custom Labels
- Training Hours: time of training required to build a custom model (train a model)
  - $1.38 / hour
- Inference Hours:  time your trained custom model is available to process images (run a model)
  - If you do not deprovision your resources, you will continue to be charged even if no images are processed.
  - $4 / hour


### API call
Group 1: $0.0013 for 0-1 million images ...
- AssociateFaces / DisassociateFaces
- CompareFaces / IndexFaces / SearchFacesbyImage / SearchFaces
- SearchUsersByImage / SearchUsers

Group 2: $0.0013 for 0-1 million images ...
- DetectFaces / DetectModerationLabels / DetectLabels / DetectText / DetectPPE / RecognizeCelebrities

