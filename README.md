🛡️ Trustworthy and Reliable Deep Learning

A Django-based Cyber Attack Detection & Service Management System

This project is a web-based platform built using Django that enables remote users to submit activity data and receive predictions about potential cyber attack types using machine learning models. Service providers can manage users, train/update models, analyze datasets, and monitor detection reports in real-time.

🚀 Key Features
Role	Features
Remote User	Submit data for analysis, view predictions, access results dashboard
Service Provider	Upload/handle datasets, train ML models, manage remote users, view analytics and logs
ML Engine	Uses labeled datasets to classify cyber attacks with improved reliability and detection accuracy

The system promotes secure data handling, high model reliability, and practical deployment of ML in cybersecurity scenarios.

🏗️ Project Structure


trustworthy_and_reliable_deep_learning/
│
├── manage.py
├── db.sqlite3
│
├── trustworthy_and_reliable_deep_learning/   # Django settings & core config
│
├── Service_Provider/                         # Service provider views, models, control panel
├── Remote_User/                              # Remote user request handling & UI
│
├── Template/                                 # HTML templates for both apps
│   ├── RUser/
│   └── SProvider/
│
├── Datasets.csv
└── Labled_data.csv                           # Training dataset (note spelling)
