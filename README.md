# Image2Price — ML-Powered Product Cataloging & Price Prediction

Image2Price is an end-to-end machine learning system designed to automate product cataloging and price prediction for e-commerce products.

The system processes **74,999 product images** along with textual metadata, performs automated text extraction and feature engineering, and uses machine learning models to predict product prices. It also combines image-based and text-based information through **multimodal data fusion** to improve prediction performance.

## 🚀 Key Features

* **Automated Product Cataloging**
  Extracts useful information from product images and associated textual metadata to reduce manual cataloging effort.

* **Multimodal Data Processing**
  Combines visual information from product images with textual product metadata.

* **Price Prediction**
  Uses machine learning to estimate product prices from extracted product features.

* **Model Comparison**
  Evaluates multiple machine learning approaches to identify an effective predictive model.

* **Large-Scale Dataset Processing**
  Designed and evaluated on a dataset containing approximately **75K product images**.

## 📊 Results

| Metric                                |        Result |
| ------------------------------------- | ------------: |
| Products / Images Processed           |        74,999 |
| Models Evaluated                      |             7 |
| Final Model                           | Random Forest |
| SMAPE                                 |         21.1% |
| Improvement from Multimodal Fusion    |           15% |
| Reduction in Manual Cataloging Effort |           80% |

## 🧠 Machine Learning Pipeline

```text
Product Images + Textual Metadata
              │
              ▼
       Data Preprocessing
              │
              ▼
      Text / Feature Extraction
              │
              ▼
      Feature Engineering
              │
        ┌─────┴─────┐
        ▼           ▼
   Image Features  Text Features
        │           │
        └─────┬─────┘
              ▼
     Multimodal Data Fusion
              │
              ▼
       Model Training
              │
              ▼
      Model Evaluation
              │
              ▼
       Price Prediction
```

## 🤖 Models Evaluated

Multiple machine learning approaches were evaluated during development, including:

* Random Forest
* XGBoost
* Neural Network-based approaches
* Other baseline and ensemble models

The final Random Forest model achieved a **21.1% SMAPE** while maintaining competitive predictive performance and interpretability.

## 🔀 Multimodal Data Fusion

A key component of Image2Price is the combination of different sources of product information.

Instead of relying only on textual metadata or only on visual information, the system combines:

```text
Image Information
        +
Textual Information
        ↓
Multimodal Representation
        ↓
Price Prediction
```

This multimodal approach improved prediction accuracy by approximately **15% compared with single-modality baseline models**.

## 📈 Impact

The automated pipeline significantly reduces the amount of manual effort required for product cataloging.

The system achieved an estimated **80% reduction in manual cataloging time**, demonstrating how machine learning can be applied to automate large-scale e-commerce product data processing.

## 🛠️ Technology Stack

* **Python**
* **Scikit-learn**
* **Pandas**
* **NumPy**
* **Natural Language Processing (NLP)**
* **Computer Vision**
* **Random Forest**
* **XGBoost**
* **Machine Learning / Multimodal Learning**

## 📂 Project Structure

```text
final-sheet-ml.ipynb
```

> The project structure above represents a suggested organization. Update it to match the actual files and folders in this repository.

## ⚙️ Installation

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Image2Price
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ Usage

1. Prepare the product image and textual dataset.
2. Run the preprocessing pipeline.
3. Extract and engineer the required features.
4. Train the selected machine learning model.
5. Evaluate the model using the required metrics.
6. Generate product price predictions.

Update the commands in this section according to the actual scripts/notebooks included in the repository.

## 🎯 Motivation

E-commerce platforms handle enormous numbers of products, making manual catalog creation and pricing workflows time-consuming.

Image2Price explores how machine learning can automate these processes by combining **computer vision, NLP, feature engineering, and predictive modeling** into a single pipeline.

## 🔬 Future Improvements

Potential extensions include:

* Real-time product price recommendations
* More advanced vision-language models
* Automated product description generation
* Dynamic pricing based on market and demand signals
* Integration with e-commerce payment and merchant platforms
* Deployment as a production API

## 👨‍💻 Author

**Karthikeyan Gnanasekaran**

Electronics & Communication Engineering
SRM Institute of Science and Technology

* GitHub: [karthikeyanGnanasekaran](https://github.com/karthikeyanGnanasekaran)
* LinkedIn: [karthikg27](https://linkedin.com/in/karthikg27)
* LeetCode: [karthi_k_g](https://leetcode.com/u/karthi_k_g/)

## 📄 Publication

Related research work:

> **"Research on improving robustness of image classification models using universal perturbation optimization."**

Accepted for publication in **CVIP 2025 (Springer CCIS), IIT Ropar, India**.

---

⭐ If you find this project interesting, consider giving the repository a star.
