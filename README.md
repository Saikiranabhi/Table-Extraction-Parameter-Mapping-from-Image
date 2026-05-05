# 📊 Table Extraction & Parameter Mapping from Image

## 🚀 Project Overview

This project focuses on extracting structured data from an image containing tabular information. The goal is to convert an unstructured table image into a clean, machine-readable format (Excel) while also generating a visual representation of the extracted data.

The system uses Optical Character Recognition (OCR) and image processing techniques to identify parameters and their corresponding values, ensuring accurate mapping and handling of complex cases such as multi-parameter rows and missing values.

---

## 🎯 Objective

* Extract table data from an image
* Map values to corresponding parameters
* Handle special cases (split values, missing values)
* Generate structured Excel output
* Create annotated image for visual verification

---

## 🛠️ Technologies Used

* **Python**
* **OpenCV (cv2)** → Image processing
* **Pytesseract** → OCR (text extraction)
* **Pandas** → Data structuring & Excel export
* **NumPy** → Data handling
* **Matplotlib** → Visualization
* **Pillow (PIL)** → Image handling

---

## ⚙️ Workflow / Pipeline

### 1. Image Input

* Load the input image containing the table

### 2. Preprocessing

* Convert to grayscale
* Apply thresholding for better OCR accuracy

### 3. Text Extraction (OCR)

* Extract text along with bounding boxes using OCR

### 4. Data Parsing

* Separate:

  * Parameters (left column)
  * Values (right columns)

### 5. Data Cleaning

* Split values using `/`
* Split multi-parameters into individual entries
* Convert `-/-` or empty values → `NaN`

### 6. Data Mapping

* Map each value to its corresponding parameter
* Maintain column-wise records

### 7. Excel Generation

* Convert structured data into DataFrame
* Export as `output.xlsx`

### 8. Visualization

* Draw bounding boxes around extracted values
* Label each value with parameter name
* Highlight table boundaries
* Save as `annotated_output.png`

---

## 📂 Project Structure

```
project/
│
├── input_image.png
├── output.xlsx
├── annotated_output.png
├── notebook.ipynb / script.py
└── README.md
```

---

## 📊 Output

### 1. Excel File (`output.xlsx`)

* Columns → Parameters
* Rows → Records
* Clean and structured data

### 2. Annotated Image (`annotated_output.png`)

* Bounding boxes around values
* Parameter labels
* Table boundary visualization

---

## ⚠️ Special Cases Handled

* Multi-parameter rows (e.g., `PARAM A / PARAM B`)
* Split values (e.g., `0.90/1.35`)
* Missing values (`-/-` → NaN)

---

## ✅ How to Run

1. Install dependencies:

```bash
pip install opencv-python pytesseract pandas numpy matplotlib pillow
```

2. Install Tesseract OCR:

* Download and install from official source
* Set path in code:

```python
pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"
```

3. Run the notebook/script:

```bash
python script.py
```

---

## 🔍 Use Cases

* Digitizing engineering or survey tables
* Automating data entry from images
* Preprocessing data for ML pipelines
* Document analysis and extraction

---

## 🚧 Limitations

* Accuracy depends on image quality
* Complex tables may require advanced table detection
* OCR errors possible with noisy images

---

## 🔮 Future Improvements

* Use deep learning-based table detection (e.g., TableNet)
* Improve parameter-value alignment
* Add multi-table detection support
* Build UI for easy interaction

---

## 🎯 Conclusion

This project demonstrates how computer vision and OCR can be combined to transform unstructured image data into structured, usable formats, enabling automation and reducing manual effort.

---

## 👨‍💻 Author

**Kiran**

---

## 📌 Note

This project was developed as part of an **AI/ML Developer Internship** technical assignment to demonstrate skills in:

- AI integration
- Backend development
- System design
- Problem solving
