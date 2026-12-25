# Smart Crop Health

A Flask application that classifies potato leaf photos as healthy, early blight or late blight. The result includes a confidence score, crop care suggestions and weather advice.

Built as my MCA project at Integral University.

## Example predictions

| Healthy leaf | Late blight |
| --- | --- |
| ![Healthy leaf prediction](screenshots/healthy-leaf-result.png) | ![Late blight prediction](screenshots/late-blight-result.png) |

[Landing page](screenshots/landing-page.png) · [Project overview](screenshots/about-project.png) · [Workflow](screenshots/how-it-works.png) · [Upload page](screenshots/upload-page.png)

## How prediction works

1. The app checks the uploaded image for leaf features.
2. It resizes the image to 224 × 224 RGB pixels for MobileNetV2.
3. The classifier scores the three classes. The app uses an 85% confidence threshold to flag uncertain results.
4. The result page displays the prediction and relevant care guidance. Treat the prediction as a screening aid, especially when the image is unclear.

## Tech stack

| Component | Technology |
| --- | --- |
| Web application | Python, Flask, Jinja |
| Image processing | OpenCV |
| Classification | TensorFlow, Keras, MobileNetV2 transfer learning |
| Prediction history | SQLite |
| Interface | HTML, CSS, JavaScript |

## Run locally

Use Python 3.8+ and pip in a virtual environment.


```bash
git clone https://github.com/malik123arsalan/Smart-Crop-Health-and-Disease-Recommendation.git smart-crop-health
cd smart-crop-health
python -m pip install -r requirements.txt
python app.py
```

Open [the local app](http://localhost:8000) and upload a potato leaf photo. The repository includes the trained model in `potato_model.h5`. See `train_model.py` for the training workflow.

## Future work

- Extend classification to other crops.
- Add multilingual care recommendations.
- Improve mobile support for use in the field.
