# Power Quality Classification Using Machine Learning

## Project Overview
This project uses Machine Learning to classify electrical power quality disturbances from voltage waveform signals.

The project uses the SEED Power Quality Disturbance Dataset and compares two classification algorithms: Decision Tree and Random Forest.

## Objectives
- Analyze electrical power quality waveforms.
- Identify different power quality disturbances.
- Train Machine Learning classification models.
- Compare model performance using accuracy and confusion matrices.

## Dataset Information
- Dataset: SEED – Power Quality Disturbance Dataset
- Total classes: 17
- Signals per class: 1,000
- Total signals: 17,000
- Samples per signal: 100
- Fundamental frequency: 50 Hz
- Sampling frequency: 5 kHz

Dataset source: [Kaggle – SEED Power Quality Disturbance Dataset](https://www.kaggle.com/datasets/sumairaziz/seed-power-quality-disturbance-dataset)

## Power Quality Disturbance Classes
1. Pure Sinusoidal
2. Sag
3. Swell
4. Interruption
5. Transient
6. Oscillatory Transient
7. Harmonics
8. Harmonics with Sag
9. Harmonics with Swell
10. Flicker
11. Flicker with Sag
12. Flicker with Swell
13. Sag with Oscillatory Transient
14. Swell with Oscillatory Transient
15. Sag with Harmonics
16. Swell with Harmonics
17. Notch

## Machine Learning Algorithms
- Decision Tree Classifier
- Random Forest Classifier

## Results

| Algorithm | Accuracy |
|---|---:|
| Decision Tree | 64.03% |
| Random Forest | 78.47% |

Random Forest achieved better accuracy in this experiment.
## Visual Results

### Normal Sinusoidal Waveform
![Normal Waveform](normal_waveform.png)

### Power Quality Waveforms
![All Waveforms](all_waveforms.png)

### Comparsion of Power Quality Singals
![Comparsion of Power Quality Singals](comparison_of_power_quality_signals.png)

### Dataset Distribution
![Dataset Distribution](dataset_distribution.png)

### Model Accuracy Comparison
![Model Comparison](model_comparison.png)

### Random Forest Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Kaggle Notebook
- GitHub

## How to Run
1. Download the notebook from this repository.
2. Open it using Kaggle or Jupyter Notebook.
3. Download or attach the SEED dataset.
4. Update the dataset path if necessary.
5. Run the notebook cells in order.

## Future Improvements
- Improve classification accuracy.
- Explore additional Machine Learning algorithms.
- Apply signal-processing techniques.
- Improve classification of combined power quality disturbances.

## Author
Tamilvel Mugunthan S

Electrical and Electronics Engineering (EEE)
