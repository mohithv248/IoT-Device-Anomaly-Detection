IoT Device Anomaly Detection Using Machine Learning

📌 Project Overview

This project focuses on detecting abnormal behaviour in Internet of Things (IoT) devices using Machine Learning. It analyses sensor parameters to identify unusual device activity and detect potential anomalies.

The system uses the Isolation Forest algorithm to distinguish normal device behaviour from abnormal behaviour.

🎯 Objectives

- Monitor IoT device sensor parameters.
- Identify unusual sensor readings.
- Detect abnormal device behaviour automatically.
- Improve IoT device monitoring and reliability.

🛠️ Technologies Used

- Python
- Kaggle Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

🤖 Machine Learning Algorithm

Isolation Forest – Unsupervised Machine Learning

Isolation Forest identifies anomalies by isolating unusual data points from normal observations.

📊 Input Parameters

The model analyses five IoT parameters:

1. Temperature
2. Humidity
3. Voltage
4. Current
5. Network Traffic

⚙️ Project Workflow

1. Generate IoT sensor dataset.
2. Visualize sensor readings.
3. Preprocess and normalize the data.
4. Train the Isolation Forest model.
5. Predict abnormal device behaviour.
6. Evaluate model performance.
7. Test new IoT device readings.

📈 Output

The system classifies IoT device readings into two categories:

- Normal: Device operating within expected conditions.
- Anomaly Detected: Unusual device behaviour identified.

🏭 Applications

- Industrial IoT monitoring
- Smart home monitoring
- IoT device security
- Sensor fault detection
- Network traffic monitoring

🚀 Future Enhancements

- Real-time IoT sensor integration.
- ESP32 and STM32 hardware connectivity.
- Live anomaly detection dashboard.
- Automated alert notifications.
- Testing with real-world IoT datasets.

📁 Project Files

- "IoT_Device_Anomaly_Detection.ipynb" – Complete Kaggle implementation.
- "README.md" – Project documentation.
- "requirements.txt" – Required Python libraries.

⚠️ Dataset Information

This initial implementation uses synthetically generated IoT sensor readings with injected anomalies. Real-world dataset validation is planned as a future enhancement.

👨‍💻 Author

Mohith V

Electronics and Communication Engineering

GitHub: "mohithv248" (https://github.com/mohithv248)

---

⭐ If you find this project interesting, feel free to explore the repository!
