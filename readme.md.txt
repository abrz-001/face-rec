# Automated Attendance System using Face Recognition

This project is a complete system for capturing student attendance automatically using facial recognition. It uses a webcam to detect and identify registered students, then logs their attendance (name, date, time) into an SQLite database.

The system is composed of several key parts:
1.  **Face Capture**: A script to enroll new students by capturing their faces.
2.  **Model Training**: A script to train a machine learning model on the captured faces.
3.  **Face Recognition**: The main script that runs the webcam, recognizes students, and marks their attendance.
4.  **Attendance Viewer**: A GUI (and CLI) to view the attendance log from the database.

## Features

* **Real-time Face Recognition**: Uses `keras-facenet` for high-accuracy face embedding generation.
* **Automated Database Logging**: Automatically logs attendance to an SQLite database when a known face is detected.
* **Persistent Storage**: Attendance records are stored in an `attendance/attendance.db` file.
* **Easy Enrollment**: Simple script to add new students to the dataset.
* **GUI Viewer**: A user-friendly `tkinter` application to view and refresh the attendance log.
* **CLI Viewer**: A simple command-line script to quickly view all attendance records.

## Project Structure

The project is organized into the following directories and files:

automated-attendance/ ├── attendance/ │ └── attendance.db # (Auto-generated) Database file to store records. ├── dataset/ │ └── <student_name>/ # (Auto-generated) Folders for each student. │ ├── <student_name>_1.jpg │ └── ... ├── models/ │ ├── faces_recognition.pkl # (Auto-generated) The trained SVM model. │ └── label_encoder.pkl # (Auto-generated) The label encoder for names. ├── src/ │ ├── attendance_ui.py # GUI application to view attendance. │ ├── database_handler.py # Manages all database interactions (create, add, get). │ ├── recognize_faces.py # Main script: runs webcam for real-time recognition. │ ├── train_model.py # Script to train the model on the 'dataset' images. │ └── view_attendance.py # CLI script to print attendance records. ├── capture_faces.py # Standalone script to add new student faces. └── README.md # This file


## Setup and Installation

### 1. Prerequisites
* Python 3.8 or newer
* A webcam

### 2. Clone the Repository
Clone this project to your local machine:
```bash
git clone <your-repository-url>
cd automated-attendance

3. Create a Virtual Environment (Recommended)

Bash

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
.\venv\Scripts\activate

4. Install Dependencies

This project relies on several key libraries. You can install them all using pip:
Bash

pip install tensorflow opencv-python scikit-learn keras-facenet mtcnn numpy

    tensorflow & keras-facenet: For the core face embedding models.

    opencv-python: For accessing the webcam and handling video frames.

    scikit-learn: For training the SVM classifier.

    mtcnn: For reliable face detection during the capture phase.

    numpy: For numerical operations.

How to Use the System

Follow these steps in order to get the system running.

Step 1: Capture Student Faces (Enrollment)

Before you can recognize anyone, you must add their faces to the dataset.

    Run the capture_faces.py script from the root directory of the project.
    Bash

    python capture_faces.py

    You will be prompted to enter the student's name.

    A webcam window will open. Position the student's face in the frame. The script will automatically detect the face and save 50 cropped images to dataset/<student_name>/.

    Repeat this process for every student you want to enroll.

Step 2: Train the Recognition Model

After adding new students, you must re-train the model.

    Run the train_model.py script from the src/ directory.
    Bash

    python src/train_model.py

    The script will:

        Load all images from the dataset/ folder.

        Generate face embeddings using keras-facenet.

        Train a Support Vector Classifier (SVC) on the embeddings.

        Save the trained model to models/faces_recognition.pkl and the name encoder to models/label_encoder.pkl.

Note: You must re-run this script every time you add a new student to the dataset/ folder.

Step 3: Run the Attendance System

This is the main script that performs real-time recognition and marks attendance.

    Run the recognize_faces.py script from the src/ directory.
    Bash

    python src/recognize_faces.py

    Your webcam will activate.

    When the system recognizes a registered student, it will draw a green box with their name and confidence score.

    Upon successful recognition, it will automatically call mark_attendance and save a record to the attendance/attendance.db database.

    To prevent duplicate entries in a single session, the script maintains a recognized_today set.

    Press 'q' to quit the application.

Step 4: View Attendance Records

You have two options for viewing the attendance log.

Option A: GUI Viewer (Recommended)

    Run the attendance_ui.py script.
    Bash

    python src/attendance_ui.py

    A desktop application will open, displaying all attendance records in a table.

    Click the "Refresh Data" button to load any new records that were added while the app was open.

Option B: Command-Line (CLI) Viewer

    Run the view_attendance.py script.
    Bash

    python src/view_attendance.py

    This will print a formatted list of all attendance records directly to your terminal.

Key Components Explained

    capture_faces.py: Uses mtcnn to detect faces, which is fast and effective for capturing dataset images. It saves 50 images per person to ensure the model has enough data to train on.

    src/train_model.py: The core of the recognition engine. It uses keras-facenet to convert each face image into a 512-dimension "embedding" (a vector of numbers). An SVC (Support Vector Classifier) is then trained to find the patterns that separate these embeddings by person.

    src/recognize_faces.py: This script uses keras-facenet to find faces in the live video feed and generate embeddings for them on the fly. It then feeds this embedding into the loaded SVC model, which predicts the person's name. If the prediction confidence is high (e.g., > 60%), it logs the attendance.

    src/database_handler.py: A helper module that abstracts all database logic. It uses Python's built-in sqlite3 library to create the database and table, add new records, and fetch all records. This keeps the main scripts cleaner.

    src/attendance_ui.py: A tkinter application that provides a user-friendly way to see the data. It uses a ttk.Treeview widget to display the database records in a structured table.