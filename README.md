# Healthcare Chatbot - AI-Powered Disease Prediction System

## 🏥 Project Overview

This is an intelligent healthcare chatbot system that uses machine learning to predict diseases based on symptoms provided by users. The system employs Decision Tree and Support Vector Machine (SVM) algorithms to analyze symptoms and provide potential disease diagnoses along with descriptions and precautionary measures.

## ✨ Key Features

- **Interactive Symptom Analysis**: Users can input their symptoms through a conversational interface
- **Disease Prediction**: Uses trained ML models to predict potential diseases based on symptoms
- **Symptom Severity Assessment**: Evaluates symptom severity and duration to determine urgency
- **Disease Descriptions**: Provides detailed information about predicted diseases
- **Precautionary Measures**: Offers specific recommendations for each predicted condition
- **Text-to-Speech Support**: Optional voice output for accessibility (using pyttsx3)
- **Pattern Matching**: Intelligent symptom matching with fuzzy search capabilities

## 🗂️ Project Structure

```
healthcare-chatbot-master/
├── chat_bot.py                    # Main application file
├── requirements.txt               # Python dependencies
├── Data/                         # Training and testing datasets
│   ├── Training.csv              # Main training dataset (4,920+ records)
│   ├── Testing.csv               # Test dataset for validation
│   └── dataset.csv               # Additional dataset
├── MasterData/                   # Reference data files
│   ├── symptom_Description.csv   # Disease descriptions
│   ├── symptom_precaution.csv    # Precautionary measures
│   └── Symptom_severity.csv      # Symptom severity ratings
└── README.md                     # This documentation
```

## 📊 Dataset Information

### Training Data
- **Size**: 4,920+ records
- **Features**: 132 different symptoms (binary encoded)
- **Diseases**: 41 different diseases including:
  - Fungal infections
  - Allergies
  - GERD (Gastroesophageal Reflux Disease)
  - Diabetes
  - Hypertension
  - Common cold
  - And many more...

### Symptom Categories
The system covers a wide range of symptoms including:
- **Skin-related**: itching, skin rash, nodal skin eruptions
- **Respiratory**: cough, breathlessness, chest pain
- **Gastrointestinal**: stomach pain, nausea, vomiting, diarrhea
- **Neurological**: headache, dizziness, blurred vision
- **Musculoskeletal**: joint pain, muscle weakness, back pain
- **General**: fatigue, fever, weight changes

## 🚀 Installation & Setup

### Prerequisites
- Python 3.6 or higher
- pip (Python package installer)

### Installation Steps

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd healthcare-chatbot-master
   ```

2. **Install required dependencies**
   ```bash
   # For Python 3.13 compatibility, use pre-compiled wheels
   pip install --only-binary=all -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python chat_bot.py
   ```

### Troubleshooting

**Python 3.13 Compatibility**: If you encounter compilation errors with scikit-learn on Python 3.13, the `--only-binary=all` flag ensures pre-compiled wheels are used instead of building from source.

## 🔧 Dependencies

The project requires the following Python packages:

- **scikit-learn**: Machine learning algorithms (Decision Tree, SVM)
- **pandas**: Data manipulation and analysis
- **pyttsx3**: Text-to-speech functionality
- **numpy**: Numerical computing

## 🤖 How It Works

### 1. Data Preprocessing
- Loads training and testing datasets
- Encodes categorical data using LabelEncoder
- Splits data into training and testing sets (67% train, 33% test)

### 2. Model Training
- **Decision Tree Classifier**: Primary model for disease prediction
- **Support Vector Machine (SVM)**: Secondary model for validation
- Cross-validation to ensure model reliability

### 3. Interactive Diagnosis Process
1. **User Input**: User enters their name and primary symptom
2. **Symptom Matching**: System uses pattern matching to find related symptoms
3. **Duration Assessment**: Asks for symptom duration in days
4. **Severity Calculation**: Evaluates symptom severity based on duration and type
5. **Disease Prediction**: Uses trained models to predict potential diseases
6. **Information Display**: Shows disease description and precautionary measures

### 4. Output Features
- **Disease Prediction**: Primary and secondary predictions
- **Severity Assessment**: Urgency level (consult doctor vs. take precautions)
- **Disease Description**: Detailed information about the condition
- **Precautionary Measures**: 4 specific recommendations for each disease

## 💡 Usage Example

```
-----------------------------------HealthCare ChatBot-----------------------------------

Your Name? -> John
Hello, John

Enter the symptom you are experiencing -> headache
searches related to input: 
0) headache
Select the one you meant (0 - 0): 0

Okay. From how many days ? : 3

Are you experiencing any 
fever ? : yes
nausea ? : no
vomiting ? : no
...

You may have Common Cold
Common cold is a viral infection of your nose and throat (upper respiratory tract)...

Take following measures : 
1) drink vitamin c rich drinks
2) take vapour
3) avoid cold food
4) keep fever in check
```

## 🎯 Model Performance

- **Decision Tree**: Cross-validation scores displayed during training
- **SVM**: Accuracy score printed for comparison
- **Feature Importance**: Analyzes which symptoms are most predictive

## ⚠️ Important Disclaimers

- **Not a Medical Diagnosis**: This system is for educational and informational purposes only
- **Consult Healthcare Professionals**: Always seek professional medical advice for serious symptoms
- **Emergency Situations**: For life-threatening symptoms, contact emergency services immediately
- **Data Limitations**: Predictions are based on the training dataset and may not cover all conditions

## 🔮 Future Enhancements

- Web interface for better user experience
- Integration with medical databases
- Support for more languages
- Mobile application development
- Integration with wearable devices
- Real-time symptom monitoring

## 🤝 Contributing

Contributions are welcome! Areas for improvement include:
- Additional symptom data
- More disease categories
- Improved accuracy
- Better user interface
- Enhanced accessibility features

## 📝 License

This project is open source and available under the MIT License.

## 📞 Support

For questions or issues, please refer to the project documentation or create an issue in the repository.

---

**Remember**: This chatbot is a learning tool and should not replace professional medical consultation. Always consult with qualified healthcare providers for medical advice and treatment.