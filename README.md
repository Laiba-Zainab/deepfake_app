## Project Description

The AI-Generated Image and Deepfake Face Detector is a web-based application that analyzes face images and predicts whether an image is real or AI-generated/manipulated.

The project uses a deep learning model based on ResNet50, fine-tuned for image classification. The application processes the uploaded image, detects and prepares the face, and passes it to the trained model for prediction.

The application displays the prediction result and confidence information. It also provides a Grad-CAM visualization to help users understand which image regions influenced the model's prediction.

## Main Features

- Upload a face image.
- Detect and process the face.
- Predict whether the image is Real or Fake.
- Display prediction confidence.
- Provide Grad-CAM visualization.
- Interactive Streamlit web interface.

---

## Software Requirements

**Programming Language:** Python
**Python Version:** 3.10 or newer

### Libraries Used

| Library      | Purpose                                            |
| ------------ | -------------------------------------------------- |
| Streamlit    | Creates the web application interface              |
| PyTorch      | Runs the deep learning model                       |
| Torchvision  | Provides image transformations and model utilities |
| NumPy        | Numerical and array operations                     |
| Pandas       | Data handling                                      |
| Pillow       | Image loading and processing                       |
| Scikit-image | Image processing operations                        |
| Matplotlib   | Displays visualizations                            |

All required libraries are listed in the `requirements.txt` file.

The project uses CPU-only PyTorch wheels to reduce installation size on supported systems.

---

## Project Folder Structure

```text
deepfake_app/
│
├── __pycache__/
│
├── .streamlit/
│   └── config.toml
│
├── assets/
│   └── theme.css
│
├── model/
│   ├── best.pt
│   └── final_settings.json
│
├── samples/
│   └── README.txt
│
├── .gitignore
├── app.py
├── check_setup.py
├── model_utils.py
├── pipeline.py
├── README.md
└── requirements.txt
```

### File and Folder Descriptions

| File/Folder           | Purpose                                                                         |
| --------------------- | ------------------------------------------------------------------------------- |
| `app.py`              | Main Streamlit application                                                      |
| `pipeline.py`         | Handles image processing and prediction steps                                   |
| `model_utils.py`      | Loads the trained model and provides model utilities                            |
| `check_setup.py`      | Checks whether the project setup and model files are available                  |
| `requirements.txt`    | Contains all required Python libraries                                          |
| `model/`              | Stores the trained model and its configuration                                  |
| `best.pt`             | Contains the trained ResNet50 model weights                                     |
| `final_settings.json` | Stores model configuration settings                                             |
| `.streamlit/`         | Contains Streamlit configuration                                                |
| `config.toml`         | Configures the Streamlit application                                            |
| `assets/`             | Stores application design resources                                             |
| `theme.css`           | Contains custom styling for the application                                     |
| `samples/`            | Contains sample-related project information                                     |
| `.gitignore`          | Specifies files Git should ignore                                               |
| `README.md`           | Provides project documentation                                                  |
| `__pycache__/`        | Contains automatically generated Python cache files; not required for execution |

---

## Installation and Execution Instructions

Follow these steps to run the project on a Windows computer.

### Step 1: Install Python

Install Python 3.10 or newer.

Check the installed version:

```bash
python --version
```

### Step 2: Open the Project Folder

Open Command Prompt or the VS Code terminal and navigate to the project folder:

```bash
cd path\to\deepfake_app
```

Replace `path\to\deepfake_app` with the actual location of your project folder.

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

```bash
.venv\Scripts\activate
```

### Step 5: Install Required Libraries

First, upgrade pip:

```bash
python -m pip install --upgrade pip
```

Then install the project dependencies:

```bash
pip install -r requirements.txt
```

If PyTorch installation fails, remove the first `--extra-index-url` line from `requirements.txt` and try installing again.

### Step 6: Check the Project Setup

Run:

```bash
python check_setup.py
```

This checks whether the required project components and model files are available.

### Step 7: Run the Application

```bash
streamlit run app.py
```

### Step 8: Open the Application

The application should open automatically in your browser.

If it does not open, visit:

```text
http://localhost:8501
```

---

## Expected Output

After successfully running the application:

1. The Streamlit application interface appears.
2. The user uploads a face image.
3. The application processes the uploaded image.
4. The trained ResNet50 model analyzes the image.
5. The application displays a prediction as Real or Fake.
6. Confidence information and Grad-CAM visualization are displayed where supported.

**Expected Result:** The application provides a prediction indicating whether the uploaded face image is likely to be real or AI-generated/manipulated.

---

## 7. Model Information

| Component               | Description                 |
| ----------------------- | --------------------------- |
| Model Architecture      | ResNet50                    |
| Deep Learning Framework | PyTorch                     |
| Task                    | Binary Image Classification |
| Classes                 | Real and Fake               |
| Model Weights           | `model/best.pt`             |
| Model Configuration     | `model/final_settings.json` |
| Visualization Technique | Grad-CAM                    |

The trained model weights and configuration file are included in the `model` folder.

---

## Troubleshooting

### Problem: Model File Not Found

- Make sure `best.pt` exists inside the `model` folder.
- Make sure `final_settings.json` is also present.

### Problem: ModuleNotFoundError

Install the dependencies again:

```bash
pip install -r requirements.txt
```

### Problem: Streamlit Command Not Found

Run:

```bash
python -m streamlit run app.py
```

### Problem: No Face Detected

Try uploading a clear image in which the face is visible and not heavily cropped or covered.

---

## Conclusion

This project demonstrates the application of deep learning and computer vision techniques for detecting AI-generated and manipulated face images.

By using a fine-tuned ResNet50 model, image-processing techniques, Grad-CAM visualization, and a Streamlit interface, the system provides an accessible way to analyze face images and display classification results.

The project demonstrates practical applications of Python programming, deep learning, computer vision, image processing, and explainable AI.

---


