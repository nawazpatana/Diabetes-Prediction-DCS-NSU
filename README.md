# Diabetes Prediction Web Application

## 📋 Project Overview

This is a machine learning web application for diabetes prediction using patient health metrics. The application features a trained model that predicts diabetes risk based on clinical parameters, deployed through a user-friendly web interface.

## 🏗️ Project Structure

```
DIABETES-PREDICTION-DCS-NSU/
├── config/                    # Configuration files
│   └── config.local          # Local configuration settings
├── data/                     # Data storage
│   ├── diabetes.csv          # Main dataset
│   └── diabetes.csv.dvc      # Data version control file
├── Docker/                   # Containerization files
│   ├── docker-compose.yml    # Multi-container orchestration
│   └── Dockerfile            # Docker image configuration
├── models/                   # Trained models and scalers
│   ├── best_diabetes_model.pkl  # Optimized prediction model
│   └── scaler.pkl            # Feature scaling transformer
├── src/                      # Source code
│   ├── app.py               # Main web application
│   └── train_model.py       # Model training script
├── dvc/                      # Data version control cache
├── tmp/                      # Temporary files
├── .gitignore               # Git ignore rules
├── .dvcignore              # DVC ignore rules
├── requirements.txt         # Python dependencies
├── LICENSE                  # Project license
└── README.md               # This file
```

## 🚀 Features

- **Machine Learning Model**: Pre-trained diabetes prediction model using clinical data
- **Web Interface**: User-friendly interface for inputting health parameters
- **Real-time Prediction**: Instant diabetes risk assessment
- **Docker Support**: Easy deployment using containers
- **Data Versioning**: DVC integration for tracking data changes

## 🛠️ Installation

### Prerequisites
- Python 3.8+
- Docker & Docker Compose (for containerized deployment)
- Git

### Local Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd DIABETES-PREDICTION-DCS-NSU
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up data**
   ```bash
   dvc pull  # Download data files if using DVC
   ```

### Docker Deployment

1. **Build and run with Docker Compose**
   ```bash
   docker-compose up --build
   ```

2. **Access the application**
   - Open browser and navigate to: `http://localhost:8501`

## 📊 Model Details

The prediction model uses the following features:
- Pregnancies
- Glucose level
- Blood pressure
- Skin thickness
- Insulin level
- BMI (Body Mass Index)
- Diabetes pedigree function
- Age

**Model Files:**
- `best_diabetes_model.pkl`: Serialized trained model
- `scaler.pkl`: Feature scaler for data preprocessing

## 💻 Usage

1. **Start the application**:
   ```bash
   python src/app.py
   ```

2. **Access the web interface** at the provided URL (typically `http://localhost:8501`)

3. **Input patient health parameters** in the provided form fields

4. **Get prediction**: Click the predict button to receive diabetes risk assessment

## 🔧 Development

### Training the Model
To retrain the model with updated data:
```bash
python src/train_model.py
```

### Data Version Control
This project uses DVC for data management:
```bash
# Track data changes
dvc add data/diabetes.csv

# Push changes to remote storage
dvc push

# Pull latest data
dvc pull
```

## 🐳 Docker Configuration

The application includes complete Docker support:

- **Dockerfile**: Defines the application container
- **docker-compose.yml**: Orchestrates multi-service deployment
- **Port configuration**: Default port 8501 for web access

## 📝 License

This project is licensed under the terms specified in the LICENSE file.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request
