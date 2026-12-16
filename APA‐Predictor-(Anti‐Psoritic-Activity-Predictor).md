# APA-Predict: Anti-Psoriatic Activity Predictor

**A Machine Learning–Driven QSAR Web Application for Predicting Anti-Psoriatic Activity**

APA-Predict is a web-based computational tool developed using Python and Streamlit to predict the anti-psoriatic activity of chemical compounds through a Quantitative Structure–Activity Relationship (QSAR) approach.

The application employs a Multiple Linear Regression (MLR) model to predict the biological activity of query molecules expressed as pIC50 values. It automatically calculates the required molecular descriptors from uploaded Structure Data File (SDF) structures using PaDEL-Descriptor.

The application also incorporates an Applicability Domain (AD) assessment to evaluate whether query compounds fall within the descriptor and predicted activity ranges defined during model development.

---

## 1. Key Features

- **Machine Learning Prediction:** Predicts anti-psoriatic activity using a trained Multiple Linear Regression model.
- **Automated Molecular Descriptor Calculation:** Calculates molecular descriptors directly from uploaded SDF structures using PaDEL.
- **Three Selected Molecular Descriptors:** Utilizes GATS2p, MDEC-33, and MOMI-YZ.
- **Applicability Domain Assessment:** Evaluates whether query compounds fall within the defined model applicability domain.
- **Batch Processing:** Supports uploading and processing up to 50 SDF files per submission.
- **Prediction Visualization:** Displays calculated descriptors, predicted pIC50 values, and applicability domain results.
- **Downloadable Results:** Allows users to export prediction results in CSV format.
- **Interactive Web Interface:** Provides a user-friendly interface developed using Streamlit.

## 2. Scientific Background

Quantitative Structure–Activity Relationship (QSAR) modeling establishes mathematical relationships between molecular descriptors and experimentally measured biological activities.

APA-Predict uses a Multiple Linear Regression (MLR) model to estimate the anti-psoriatic activity of query compounds based on three selected molecular descriptors:

1. GATS2p
2. MDEC-33
3. MOMI-YZ

The regression equation implemented in the application is:

**pIC50 = (4.229327827 × GATS2p) + (0.131532804 × MDEC-33) − (0.160023083 × MOMI-YZ) + 2.097309883**

The calculated pIC50 values are subsequently evaluated using the defined applicability domain criteria.

## 3. Software and System Requirements

Before installing APA-Predict, ensure that the following software is available:

| Software | Requirement |
|---|---|
| Python | Python 3.10 recommended |
| Java | Java Runtime Environment (JRE) or JDK |
| pip | Python package installer |
| Operating System | Windows, Linux, or macOS |
| Internet | Required for initial package installation |

Java must be installed and accessible through the system PATH for PaDEL descriptor calculation.

Check your installations:

```bash
python --version
pip --version
java -version
```

## 4. Installation and Setup

### Step 1. Clone the GitHub Repository

Open your terminal or command prompt and execute:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd APA-Predict
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the actual repository URL.

### Step 2. Create a Virtual Environment

Creating a virtual environment is recommended to avoid conflicts with other Python packages.

**Windows:**

```bash
python -m venv apa_env
apa_env\Scripts\activate
```

**Linux/macOS:**

```bash
python3 -m venv apa_env
source apa_env/bin/activate
```

### Step 3. Install Required Python Packages

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required packages:

```bash
pip install streamlit pandas numpy joblib scikit-learn padelpy
```

### Step 4. Verify Java Installation

PaDEL requires Java to calculate molecular descriptors.

Verify Java availability:

```bash
java -version
```

If Java is not installed, install a compatible Java Runtime Environment or JDK and configure the JAVA_HOME and PATH environment variables.

### Step 5. Launch APA-Predict

After completing the installation, execute:

```bash
streamlit run app.py
```

The application will become accessible through your default web browser.

**Local application URL:**

http://localhost:8501

## 5. How to Use APA-Predict

### Step 1. Prepare Molecular Structures

Prepare your query compounds in SDF (.sdf) format.

Molecular structures can be obtained from chemical databases such as PubChem:

https://pubchem.ncbi.nlm.nih.gov/

For optimal descriptor calculation, provide valid molecular structures with appropriate structural information. The application is configured to attempt 3D coordinate generation using PaDEL.

### Step 2. Upload SDF Files

- Open the APA-Predict application.
- Navigate to the Prediction section.
- Select one or more SDF files using the file uploader.
- A maximum of 50 SDF files can be uploaded in a single submission.

### Step 3. Calculate Descriptors and Predict pIC50

Click the following button:

**Calculate Descriptors & Predict pIC50**

The application automatically:

1. Processes the uploaded molecular structures.
2. Calculates the required molecular descriptors using PaDEL.
3. Extracts GATS2p, MDEC-33, and MOMI-YZ.
4. Applies the trained MLR model.
5. Predicts the pIC50 values.
6. Evaluates the applicability domain of each compound.

### Step 4. Interpret Prediction Results

The application provides the following information:

- Molecular identification.
- Calculated molecular descriptor values.
- Predicted pIC50 values.
- Applicability domain status.
- Prediction interpretation.
- Variables responsible for an outside-domain assessment.

### Step 5. Download Prediction Results

After processing, users can download the complete prediction results using the **Download Prediction Results** button.

The results are exported in CSV format for further analysis.

## 6. Molecular Descriptors

APA-Predict uses three selected molecular descriptors:

| Descriptor | Description |
|---|---|
| GATS2p | Geary autocorrelation descriptor at lag 2 weighted by polarizability |
| MDEC-33 | Molecular distance edge between all primary and tertiary carbons at topological distance 3 |
| MOMI-YZ | Molecular moment of inertia around the YZ plane |

These descriptors are calculated automatically from the uploaded SDF molecular structures.

## 7. Applicability Domain (AD)

An applicability domain assessment is incorporated to identify whether query compounds fall within the defined descriptor and predicted activity ranges of the QSAR model.

The application uses the following thresholds:

| Parameter | Minimum | Maximum |
|---|---:|---:|
| Predicted pIC50 | 5.000000 | 8.899974 |
| GATS2p | 0.817456 | 1.270734 |
| MDEC-33 | 0.000000 | 19.952220 |
| MOMI-YZ | 1.179981 | 13.545070 |

Two categories are reported:

**Within Applicability Domain**

Compounds satisfying all defined thresholds are classified as within the applicability domain. Their predicted activity can be interpreted within the model's defined applicability range.

**Outside Applicability Domain**

Compounds exceeding or falling below one or more defined thresholds are classified as outside the applicability domain. Their predicted activity should be interpreted with caution.

## 8. Output Files

APA-Predict generates a downloadable CSV file:

`QSAR_SDF_pIC50_Predictions.csv`

The output includes:

| Output Parameter | Description |
|---|---|
| Molecule | Compound identification |
| GATS2p | Calculated molecular descriptor |
| MDEC-33 | Calculated molecular descriptor |
| MOMI-YZ | Calculated molecular descriptor |
| Source_SDF | Original uploaded SDF filename |
| Predicted_pIC50 | Predicted biological activity |
| Applicability_Domain | Within or outside applicability domain |
| Interpretation | Prediction interpretation |
| Outside_Domain_Variables | Variables outside defined thresholds |

## 9. Repository Structure

The GitHub repository should contain the following files:

```text
APA-Predict/
│
├── app.py
│
├── mlr_model.pkl
├── selected_features.pkl
│
├── csir_logo.png
├── cimap_logo.png
│
├── requirements.txt
├── README.md
│
└── LICENSE
```

**Important:** The trained model (`mlr_model.pkl`) and selected descriptor information (`selected_features.pkl`) are essential for running the application.

## 10. Requirements File

Users can install the required Python packages using the following command:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file should contain:

```text
streamlit
pandas
numpy
joblib
scikit-learn
padelpy
```

For reproducible installation, package versions should be pinned after testing the application in a clean environment. The scikit-learn version should also be compatible with the environment used to serialize the trained model.

## 11. Limitations and Disclaimer

APA-Predict is designed for computational screening and prioritization of potential anti-psoriatic compounds.

- Predicted pIC50 values represent computational estimates rather than experimentally measured biological activities.
- Prediction reliability may decrease for compounds outside the defined applicability domain.
- Molecular descriptor calculation depends on the quality and validity of the uploaded molecular structures.
- Computational predictions do not establish therapeutic efficacy, safety, or clinical suitability.
- Experimental validation is necessary to confirm the predicted biological activities.

**APA-Predict should be used as a research-support tool and not as a substitute for experimental biological evaluation or clinical assessment.**

## 12. Acknowledgements

The application incorporates a machine learning-based QSAR framework and PaDEL molecular descriptor calculation for computational screening of potential anti-psoriatic compounds.

**Institutional acknowledgement:** CSIR-Central Institute of Medicinal and Aromatic Plants (CSIR-CIMAP), Lucknow, India.

## 13. Citation

If you use APA-Predict in your research, please cite the associated research publication:

**[Insert the corresponding research article citation and DOI here.]**

## 14. Contact

For scientific queries, technical issues, or collaboration-related enquiries, please contact the corresponding developer through the contact information provided in the GitHub repository.

---

**APA-Predict | Machine Learning–Driven QSAR-Based Anti-Psoriatic Activity Prediction**