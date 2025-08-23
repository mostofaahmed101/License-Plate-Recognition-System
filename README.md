# 🚗 License Plate Recognition System (LPRS)

A **real-time License Plate Recognition System** built with **YOLOv8, EasyOCR, Tkinter, and OpenCV**.  
This system detects vehicle license plates from live camera feed, recognizes numbers (supports both **Bangla & English digits**), and matches them with details stored in a **database (Excel file)**.

![License](https://img.shields.io/badge/license-MIT-green)
![Python](https://img.shields.io/badge/python-3.12%2B-blue)
![Security](https://img.shields.io/badge/security-focused-critical)

---

## ✨ Key Features
- 🎯 **Real-time Detection** with YOLOv8.  
- 🔤 **Bangla & English OCR** support using EasyOCR.  
- 🖥️ **User-friendly GUI** with Tkinter (Dark/Light mode).  
- 📸 **Multiple Camera Support** with a dropdown selector.  
- ⚡ **Auto & Manual Capture** options for plates.  
- 📝 **Database Integration** → matches recognized plates with an Excel database.  
- 🖼️ Displays both **vehicle image** and **plate image** if stored.  
- 🌙 **Dark Mode** with saved preference in `settings.json`.  
- 🛠️ **Error Handling** → alerts when no database or no record is found.  

---

## 📂 Project Structure
```
├── dd44a497-f45a-484b-b5f3-484bebccf49b.py   # Main application file
├── vehicle_database.xlsx                     # Vehicle database (must be created by user)
├── settings.json                             # Theme settings (auto generated)
└── README.md                                 # Project documentation
```

---

## 📦 Requirements
Install dependencies before running:

```bash
pip install -r requirements.txt
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/mostofaahmed101/License-Plate-Recognition-System.git
cd License-Plate-Recognition-System
```

### 2. Prepare Database
change inside the **Excel file** named `vehicle_database.xlsx` and Input columns data such as:

- `Plate Number`
- `Owner Name`
- `Vehicle Model`
- `Number plate Image`
- `Vehicle Image`

⚠️ **Important:** Input vehicle data in this file before using the system.  
Otherwise, recognized plates will not show details.

### 3. Run the Application
```bash
python main.py
```

---

## 🎮 Usage
1. Launch the application.  
2. Select a camera from the dropdown.  
3. Use **Auto Capture** or press **Capture Plate**.  
4. Recognized plate number will appear in the text box.  
5. Press **Continue** to search in the database.  
6. If found → Vehicle details, number plate image, and vehicle image will be displayed.  

---

## 📖 Use Cases
- 🚓 Traffic monitoring & law enforcement.  
- 🅿️ Parking automation.  
- 🛣️ Toll booth automation.  
- 🔐 Security checkpoints.  
- 🚚 Fleet management.  

---

## 📘 Learning & Development
During development, I learned:  
- Real-time object detection with **YOLOv8**.  
- OCR integration with **EasyOCR**.  
- Building interactive GUIs using **Tkinter**.  
- Handling databases using **Pandas + Excel**.  
- Applying **Computer Vision** in real-world applications.  

---

## 🤝 Contribution
Contributions are welcome!  
- Fork the repository  
- Create a new branch  
- Commit your changes  
- Open a Pull Request  

---

## 📜 License
This project is licensed under the **MIT License**.  

---

## 🙌 Acknowledgements
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)  
- [EasyOCR](https://github.com/JaidedAI/EasyOCR)  
- [OpenCV](https://opencv.org/)  

---

## 💬 Feedback & Support
Follow me for more information, take a look at my other projects <br>
**Website:** https://www.mostofa-world.work.gd/ <br>
**Github:** https://github.com/mostofaahmed101

