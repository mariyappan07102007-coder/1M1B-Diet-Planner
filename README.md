# NutriAI: Sustainable Smart Nutrition & Diet Planning System Using Artificial Intelligence

## 📌 Project Overview

NutriAI is an AI-powered Nutrition and Diet Planning platform designed to help users achieve healthier lifestyles through personalized meal recommendations, calorie tracking, nutrition analysis, and sustainable food consumption practices.

The system uses Artificial Intelligence and Machine Learning to generate customized diet plans based on user profiles, health goals, and dietary preferences. It also promotes sustainability by reducing food waste through smart recipe recommendations using available ingredients.

This project is developed as part of the **1M1B AI for Sustainability Virtual Internship Program**.

---

## 🎯 Problem Statement

Many individuals struggle to maintain a healthy diet due to:

- Lack of nutritional awareness
- Busy lifestyles
- Poor meal planning
- Limited access to personalized dietary guidance
- Increasing lifestyle diseases such as obesity and diabetes
- Food wastage caused by improper meal planning

There is a need for an intelligent solution that provides personalized nutrition recommendations while promoting sustainable food consumption.

---

## 💡 Proposed Solution

NutriAI analyzes user information such as:

- Age
- Gender
- Height
- Weight
- Activity Level
- Dietary Preferences
- Fitness Goals

Using AI and Machine Learning algorithms, the system generates:

- Personalized meal plans
- Daily calorie requirements
- Nutrition insights
- Sustainable food recommendations
- Progress tracking reports

---

## 🌍 Sustainable Development Goals (SDGs)

### SDG 2 – Zero Hunger
Promotes proper nutrition and balanced food consumption.

### SDG 3 – Good Health and Well-being
Encourages healthier lifestyles and disease prevention.

### SDG 12 – Responsible Consumption and Production
Reduces food wastage through intelligent meal planning.

---

## 🚀 Key Features

### User Management
- User Registration
- User Login
- JWT Authentication
- Profile Management

### Diet Planning
- Personalized Diet Plans
- Meal Recommendations
- Daily Calorie Calculator
- BMI Calculator

### Nutrition Tracking
- Protein Tracking
- Carbohydrate Tracking
- Fat Tracking
- Water Intake Monitoring

### AI-Powered Features
- AI Nutrition Chatbot
- Food Image Recognition
- Personalized Recommendation Engine
- Smart Recipe Generator

### Health Monitoring
- Weight Tracking
- Weekly Reports
- Progress Dashboard
- Health Insights

### Sustainability Features
- Food Waste Reduction
- Local Food Suggestions
- Seasonal Food Recommendations
- Sustainable Meal Planning

---

## 🧠 Advanced AI Features

### 1. AI Food Recognition
Users can upload food images and receive:
- Food Identification
- Calorie Estimation
- Nutrition Breakdown

### 2. AI Nutrition Assistant
Chatbot capable of:
- Answering nutrition questions
- Suggesting healthy alternatives
- Providing diet recommendations

### 3. Smart Recipe Generator
Users enter available ingredients and AI suggests:
- Recipes
- Nutritional Value
- Sustainable Meal Options

### 4. Disease-Specific Diet Planning
Supports:
- Diabetes
- Heart Disease
- Hypertension
- PCOS
- Kidney Disease

---

## 🏗️ System Architecture

```
Frontend (React.js)
        │
        ▼
REST API (Flask Backend)
        │
        ▼
AI Recommendation Engine
        │
        ▼
MySQL Database
```

---

## 🛠️ Technology Stack

### Frontend
- React.js
- Tailwind CSS
- Chart.js
- Axios

### Backend
- Python
- Flask
- Flask RESTful

### Database
- MySQL

### AI & Machine Learning
- TensorFlow
- Scikit-learn
- Pandas
- NumPy

### Authentication
- JWT Authentication

---

## 📂 Project Structure

```
NutriAI/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── components/
│   ├── pages/
│   └── assets/
│
├── backend/
│   ├── app.py
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── database/
│   └── utils/
│
├── ai_models/
│   ├── recommendation_model/
│   ├── image_recognition/
│   └── chatbot/
│
├── docs/
│
├── README.md
│
└── requirements.txt
```

---

## 🗄️ Database Design

### Users Table

| Field | Type |
|---------|---------|
| user_id | INT |
| name | VARCHAR |
| age | INT |
| gender | VARCHAR |
| height | FLOAT |
| weight | FLOAT |
| activity_level | VARCHAR |

---

### Diet Plans Table

| Field | Type |
|---------|---------|
| plan_id | INT |
| user_id | INT |
| calories | INT |
| protein | FLOAT |
| carbohydrates | FLOAT |
| fat | FLOAT |

---

### Meal Logs Table

| Field | Type |
|---------|---------|
| meal_id | INT |
| user_id | INT |
| food_name | VARCHAR |
| calories | INT |
| date | DATE |

---

### Water Tracking Table

| Field | Type |
|---------|---------|
| water_id | INT |
| user_id | INT |
| intake_amount | FLOAT |

---

### Progress Reports Table

| Field | Type |
|---------|---------|
| report_id | INT |
| user_id | INT |
| bmi | FLOAT |
| weight | FLOAT |
| calories_consumed | INT |

---

## 🔄 Workflow

1. User registers and logs in.
2. User enters health profile information.
3. AI calculates BMI and calorie requirements.
4. Personalized diet plan is generated.
5. User logs meals and water intake.
6. AI analyzes nutrition consumption.
7. Dashboard displays progress and insights.
8. Weekly reports are generated automatically.

---

## 📈 Expected Outcomes

- Improved nutritional awareness
- Better health management
- Reduced food wastage
- Increased fitness tracking
- Sustainable food consumption
- Personalized wellness recommendations

---

## 🔒 Security Features

- JWT Authentication
- Password Hashing
- Role-Based Access Control
- Input Validation
- SQL Injection Prevention
- Secure API Endpoints

---

## 🔮 Future Enhancements

- Mobile Application
- Wearable Device Integration
- Voice Assistant
- Barcode Food Scanner
- Multi-language Support
- Real-Time Health Monitoring
- AI Meal Cost Optimization

---

## 👨‍💻 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/nutriai.git
cd nutriai
```

### Backend Setup

```bash
cd backend

pip install -r requirements.txt

python app.py
```

### Frontend Setup

```bash
cd frontend

npm install

npm start
```

---

## 📊 Project Benefits

### Health Benefits
- Personalized nutrition guidance
- Improved dietary habits
- Better disease prevention

### Environmental Benefits
- Reduced food waste
- Sustainable consumption

### Economic Benefits
- Optimized grocery spending
- Cost-effective meal planning

---

## 📜 License

This project is developed for educational and research purposes under the 1M1B AI for Sustainability Virtual Internship Program.

---

## 👥 Team Details

Project Name:
NutriAI: Sustainable Smart Nutrition & Diet Planning System Using Artificial Intelligence

Department:
Bachelor of Computer Applications (BCA)

Internship:
1M1B AI for Sustainability Virtual Internship

---

## ❤️ Conclusion

NutriAI combines Artificial Intelligence, Nutrition Science, and Sustainability to provide a smart, personalized, and environmentally responsible diet planning platform. The project aims to improve public health, reduce food waste, and support Sustainable Development Goals through innovative technology.
