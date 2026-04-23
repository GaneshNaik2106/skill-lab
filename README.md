# PROJECT-1 – Image Detection using Python (Raspberry Pi)

This project demonstrates how to run an image‑detection script on a Raspberry Pi using a Python virtual environment and a local image file.

---

## 1. Prerequisites

- Raspberry Pi (Raspberry Pi OS or any Linux‑based OS)
- Internet connection on the Raspberry Pi
- Python 3 and `pip` installed
- A web browser (to access GitHub)

---

## 2. Setup Steps

### 1. Turn on Raspberry Pi and connect to internet  
- Power on your Raspberry Pi.  
- Connect it to Wi‑Fi or Ethernet so it has internet access.  

### 2. Open the project repository  
- Open a web browser and navigate to:  
  ```text
  https://github.com/GaneshNaik2106/skill-lab
  ```

### 3. Download the code  
- On the GitHub page, click the **Code** button.  
- Choose **Download ZIP** and save the file to your Raspberry Pi.

### 4. Extract the ZIP file  
- Locate the downloaded ZIP file (e.g., `skill-lab-main.zip`).  
- Right‑click and choose **Extract Here** (or use the terminal: `unzip skill-lab-main.zip`).

### 5. Open the extracted folder  
- Navigate into the extracted folder (e.g., `skill‑lab‑main` or similarly named).

### 6. Open a terminal in the project folder  
- Right‑click inside the folder, then select **Open Terminal Here** (or equivalent).  
- Ensure the terminal’s current directory is the project folder.

---

## 3. Python Virtual Environment & Dependencies

Run the following commands in the terminal:

### 7. Create a virtual environment  
```bash
python -m venv skill
```

This creates an isolated Python environment named `skill`.

### 8. Activate the virtual environment  
```bash
source ./skill/bin/activate
```

Your prompt should change to show `(skill)` at the beginning.

### 9. Install required packages  
```bash
pip install -r requirements.txt
```

This installs all dependencies listed in `requirements.txt` inside the virtual environment.

---

## 4. Configure and Run the Image Detection Script

### 10. Update the input image path  
- Open the file `image_detection.py` in an editor:  
  ```bash
  nano image_detection.py
  ```
- Look for the line that sets the input image path (for example):  
  ```python
  input_image = "path/to/your/image.jpg"
  ```
- Update it to point to the location of your input image, for example:  
  ```python
  input_image = "/home/pi/Desktop/test_image.jpg"
  ```

Save and close the file.

### 11. Run the detection script  
```bash
python image_detection.py
```

The script will process the image and display the detection results (depending on how `image_detection.py` is implemented).

---

## 5. Notes

- Ensure the image file exists at the path you specify.  
- Deactivate the virtual environment after use with:  
  ```bash
  deactivate
  ```
- If you restart the Pi, repeat steps **8–11** from the project folder.

---

## 6. License

Unless otherwise specified in the repository, treat this project as a personal educational exercise and follow any license terms mentioned in the original `skill-lab` GitHub repository.
