# 👤 Face Detection & Crowd Density Estimation

## 📌 Project Overview

The **Face Detection & Crowd Density Estimation** project is a Python-based computer vision application that detects human faces and estimates the number of people in images, uploaded videos, and live camera streams.

The application uses **OpenCV Haar Cascade Classifier** for face detection and **Streamlit** to provide a simple and interactive web interface. It helps users identify the number of visible faces in different input sources in real time.

## ✨ Features

- **Image Detection:** Upload an image and detect faces with bounding boxes.
- **Video Detection:** Upload a video and identify faces frame by frame.
- **Live Camera Detection:** Detect faces through a live webcam stream.
- **Face Counting:** Display the total number of detected faces.
- **Bounding Boxes:** Highlight detected faces using green rectangles.
- **Interactive Interface:** Easy-to-use interface developed using Streamlit.

## 🛠️ Technologies Used

- Python
- OpenCV
- NumPy
- Streamlit
- Streamlit-WebRTC
- Pillow (PIL)

## 📂 Project Structure

```text
Face-Detection-Crowd-Estimation/
│
├── app.py                  # Main Streamlit application
├── requirements.txt        # Project dependencies
├── README.md               # Project documentation
└── haarcascade_frontalface_default.xml
```

*Note: OpenCV provides the Haar Cascade XML file through its built-in haarcascades directory.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Face-Detection-Crowd-Estimation
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install the packages individually:

```bash
pip install streamlit opencv-python numpy pillow streamlit-webrtc
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 📸 How to Use

1. Launch the Streamlit application.
2. Select the input type from the sidebar:
   - Image
   - Video
   - Live Camera
3. Upload an image or video, or allow webcam access.
4. The application detects faces and draws bounding boxes.
5. View the total detected face count.

## 🔍 Working Methodology

1. **Input Collection:** Accepts images, videos, or live camera streams.
2. **Grayscale Conversion:** Converts input frames into grayscale images to simplify processing.
3. **Face Detection:** Uses OpenCV's Haar Cascade Classifier to identify faces.
4. **Face Counting:** Calculates the number of detected faces using the detection results.
5. **Visualization:** Draws rectangular bounding boxes around detected faces and displays the count.

## 🔐 Privacy

- The application processes images and video frames for face detection.
- No permanent face image database is created by the application.
- Live camera access requires user permission.

## ⚠️ Limitations

- Detection accuracy may decrease in low-light conditions.
- Overlapping faces can affect detection results.
- Haar Cascade may not detect faces at extreme angles or very small sizes.
- Face detection results depend on image quality and camera resolution.

## 🚀 Future Enhancements

- Improve detection accuracy using advanced deep learning models.
- Add real-time crowd density classification.
- Generate crowd statistics and visual reports.
- Improve detection under low-light conditions.
- Add people counting and analytics dashboards.

## 👩‍💻 Author

**Mohana Pavani Tadi**

- GitHub: https://github.com/Mohanapavani03

---

⭐ If you find this project useful, feel free to star the repository!
