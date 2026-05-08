# Geolocated-Garbage-type-detection-of-major-parts-in-Dhaka-city
# Garbage Type Detection in Dhaka City using YOLOv8

A machine learning research project to detect and classify types of garbage found across different locations in Dhaka, Bangladesh using computer vision and object detection.

---

## Overview

Urban waste management is a major challenge in Dhaka City. This project aims to build an object detection model capable of identifying different types of garbage from street-level images collected across various locations in Dhaka. The model was trained using YOLOv8 and the dataset was annotated and hosted on Roboflow.

The geo-located image dataset covers 12+ real locations across Dhaka, including Karwanbazar, Mirpur, Rampura, Abdullahpur, and more — with a total of 1,396 labeled data points.

---

## Garbage Classes Detected

The model is trained to identify the following 10 categories of waste:

- Chips or Food Packet
- Organic Waste
- Paper Box / Container
- Paper Cup
- Paper Waste
- Plastic Bottle
- Plastic Cup
- Plastic Straws
- Plastic Waste
- Polythene

---

## Dataset

- Platform: Roboflow (https://universe.roboflow.com/dip-abbd6/ml-project-eexxs)
- Total Images: 1,396 (geo-located across Dhaka)
- Data Sources: Directly extracted field images (1,130) and imputed/perturbed geo-locations (266)
- Coverage: Abdullahpur Bus Stand, Airport area, Beraid Ghat, Karwanbazar, Kuril, Mirpur-2, Mirpur-11, Mohammadpur Town Hall, Dhanmondi Lake, Rampura-Badda Road, Shahjapur Lake, TSC, New Market

The dataset includes GPS coordinates (latitude/longitude) for each image, enabling spatial analysis of waste distribution across the city.

---

## Model Training

- Model: YOLOv8s (Small) via Ultralytics
- Image Size: 640x640
- Epochs: 50
- Batch Size: 16
- Learning Rate: 0.001
- Early Stopping Patience: 20 epochs
- Dataset Version: Version 8 from Roboflow

---

## Project Structure

```
├── Ml_trainig_V2.ipynb                   # Main training notebook
├── final_geolocated_data_perturbed.csv   # Geo-located dataset with coordinates
└── README.md
```

---

## How to Run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install roboflow ultralytics
   ```
3. Open and run `Ml_trainig_V2.ipynb` in Google Colab or Jupyter Notebook
4. The notebook will automatically download the dataset from Roboflow and begin training

---

## Team

| Name | Role |
|---|---|
| Abdullah Al Khobaer | Data Collection, Research Design & Methodology |
| Mithila Arunima Majumder | Team Member |
| Koushik Kumar Roy | Data Collection , Code impletation and training |
| Md Jannatul Nayeem | Team Member |
| Rifat Sumaiya Porag | Team Member |

Supervisor: Dr. Ohidujjaman
Institution: United International University, Dhaka, Bangladesh

---

## Contribution Note

I was responsible for field data collection across multiple locations in Dhaka city and contributed to designing the logical framework and methodology for conducting the research.

---

## License

This project is for academic and research purposes only.
