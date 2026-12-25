# 🌱 CarbonTrack
### Cloud-Based Personal Carbon Footprint Tracking & Analytics Platform

<p align="center">
  <img src="https://img.shields.io/badge/Project-CarbonTrack-2E8B57?style=for-the-badge&logo=leaflet&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloud_Computing-Enabled-2196F3?style=for-the-badge&logo=icloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Full_Stack-Application-8E44AD?style=for-the-badge" />
</p>

<p align="center">
  <strong>Track • Analyze • Compare • Reduce</strong>
</p>

<p align="center">
  A cloud-based sustainability platform that helps individuals calculate, monitor, and analyze their estimated carbon footprint through interactive dashboards and personalized insights.
</p>

## 🌐 Connect With Me

<p align="center">
  <a href="https://abhinayakuchi-source.github.io/kuchi-abhinaya-portfolio/">
    <img src="https://img.shields.io/badge/🌐_PORTFOLIO-Visit_My_Website-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/>
  </a>
  <a href="https://www.linkedin.com/in/abhinaya-kuchi/">
    <img src="https://img.shields.io/badge/LINKEDIN-Connect_With_Me-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/abhinayakuchi-source">
    <img src="https://img.shields.io/badge/GITHUB-Explore_My_Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

## 🚀 Explore CarbonTrack

<p align="center">
  <a href="https://carbontrack-platform.netlify.app/">
    <img src="https://img.shields.io/badge/🚀_LIVE_APPLICATION-Visit_CarbonTrack-2E8B57?style=for-the-badge&logo=netlify&logoColor=white" />
  </a>
  <a href="https://carbontrack-api-p2lz.onrender.com/">
    <img src="https://img.shields.io/badge/⚙️_BACKEND_API-Explore_API-512BD4?style=for-the-badge&logo=render&logoColor=white" />
  </a>
  <a href="https://github.com/abhinayakuchi-source/cloud-based-Personal-Carbon-Footprint-Tracker">
    <img src="https://img.shields.io/badge/📂_SOURCE_CODE-View_Repository-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

## 📌 Project Overview

CarbonTrack is a full-stack, cloud-based personal carbon footprint tracking and analytics platform designed to help individuals understand the environmental impact of their everyday activities.

The application calculates estimated carbon emissions across four major categories:

- 🚗 Transportation
- ⚡ Electricity
- 🍃 Food
- 🌿 Lifestyle

Users can record their activities, monitor historical emissions, visualize category-wise analytics, compare emission periods, establish monthly carbon goals, and receive personalized sustainability recommendations.

The platform combines frontend technologies, REST API development, cloud database management, authentication, and interactive data visualization.

## ✨ Key Features

### 👤 User Management & Authentication

- User registration and secure login
- JWT-based authentication
- Password hashing using bcryptjs
- Protected application pages and API routes
- Personal profile management
- Password change functionality
- User-specific data access

### 🚗 Transportation Tracking

Track estimated emissions from:

- Petrol and diesel vehicles
- Electric cars
- Motorcycles
- Buses and trains
- Public transportation
- Flights
- Travel distance

### ⚡ Electricity Tracking

- Electricity consumption tracking
- Renewable energy usage
- Household information
- Estimated electricity-related emissions

### 🍃 Food & Lifestyle Tracking

- Vegetarian and non-vegetarian food habits
- Mixed food habits
- Dairy consumption
- Lifestyle activity levels
- Estimated category-wise emissions

### 📊 Interactive Analytics Dashboard

The dashboard provides:

- Total carbon emissions
- Daily, weekly, and monthly emissions
- Average emissions
- Total calculation records
- Category-wise emission breakdown
- Highest emission source
- Monthly emission trends
- Personal carbon goal progress
- Current versus previous month comparison
- Sustainability insights

### 📈 Data Visualization

Interactive Chart.js visualizations for:

- Transportation emissions
- Electricity emissions
- Food emissions
- Lifestyle emissions
- Category comparisons
- Monthly emission trends

### 🕒 Carbon History

- View previous carbon calculations
- Filter records by today, month, or year
- Monitor historical emission patterns
- Review calculation dates and emission values

### 🎯 Personal Carbon Goals

- Set monthly carbon reduction targets
- Monitor current emissions
- Compare actual emissions with targets
- Track goal progress and percentages

### 💡 Smart Sustainability Recommendations

Receive suggestions based on emission categories, including:

- Using public transportation
- Reducing unnecessary travel
- Walking or cycling for suitable journeys
- Improving electricity efficiency
- Increasing renewable energy usage
- Choosing lower-impact meals
- Developing sustainable daily habits

### 📄 Carbon Footprint Reports

Reports include:

- Reporting period
- Total emissions
- Average emissions
- Category-wise breakdown
- Highest emission source
- Sustainability recommendations
- Historical calculation records

Supported reporting periods: Today, Week, Month, and Year.

## 🏗️ System Architecture

```text
                  🌱 CARBONTRACK
                        |
                        ▼
              ┌───────────────────┐
              │     FRONTEND      │
              │                   │
              │ HTML5 / CSS3      │
              │ Bootstrap 5       │
              │ JavaScript        │
              │ Chart.js          │
              └─────────┬─────────┘
                        |
                     REST API
                        |
                        ▼
              ┌───────────────────┐
              │      BACKEND      │
              │                   │
              │ Node.js           │
              │ Express.js        │
              │ JWT Authentication│
              │ bcryptjs          │
              └─────────┬─────────┘
                        |
                     Mongoose
                        |
                        ▼
              ┌───────────────────┐
              │   MONGODB ATLAS   │
              │                   │
              │   Cloud Database  │
              └───────────────────┘
```

## 🔄 Application Workflow

```text
             USER
               |
               ▼
         Register / Login
               |
               ▼
        JWT Authentication
               |
               ▼
        Carbon Calculator
               |
       ┌───────┼────────┐
       ▼       ▼        ▼
   Transport Electricity Food
               |
               ▼
           Lifestyle
               |
               ▼
       Carbon Calculation
               |
               ▼
          REST API
               |
               ▼
         MongoDB Atlas
               |
               ▼
       Dashboard & Analytics
               |
     ┌─────────┼──────────┐
     ▼         ▼          ▼
  History    Reports     Goals
               |
               ▼
       Recommendations
```

## ☁️ Cloud Deployment Architecture

CarbonTrack uses a three-tier cloud deployment architecture.

```text
                  INTERNET
                      |
                      ▼
              ┌───────────────┐
              │    NETLIFY    │
              │               │
              │   Frontend    │
              └───────┬───────┘
                      |
                  HTTPS / API
                      |
                      ▼
              ┌───────────────┐
              │    RENDER     │
              │               │
              │ Node.js API   │
              │ Express.js    │
              └───────┬───────┘
                      |
                   Mongoose
                      |
                      ▼
              ┌───────────────┐
              │ MONGODB ATLAS │
              │               │
              │ Cloud Database│
              └───────────────┘
```

### Cloud Services

| Service | Purpose |
|---|---|
| Netlify | Frontend hosting |
| Render | Backend API hosting |
| MongoDB Atlas | Cloud database |
| GitHub | Source code management |

## 🛠️ Technology Stack

### Frontend
<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white"/>
</p>

### Backend
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/REST_API-02569B?style=flat-square"/>
  <img src="https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white"/>
</p>

### Database & Security
<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
  <img src="https://img.shields.io/badge/bcryptjs-Security-blue?style=flat-square"/>
</p>

### Cloud & Development Tools
<p>
  <img src="https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white"/>
  <img src="https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white"/>
</p>

## 📁 Project Structure

```text
Personal-Carbon-Footprint-Tracker/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── calculator.html
│   ├── history.html
│   ├── profile.html
│   ├── reports.html
│   ├── settings.html
│   │
│   ├── css/
│   │   ├── style.css
│   │   ├── calculator.css
│   │   └── history.css
│   │
│   ├── js/
│   │   ├── script.js
│   │   ├── auth.js
│   │   ├── calculator.js
│   │   ├── dashboard.js
│   │   ├── history.js
│   │   ├── profile.js
│   │   ├── reports.js
│   │   └── settings.js
│   │
│   └── assets/
│       ├── images/
│       └── icons/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   │
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── utils/
│
├── .gitignore
└── README.md
```

## 📊 Carbon Calculation Methodology

CarbonTrack estimates emissions using activity-specific inputs and emission factors.

| Category | Calculation Inputs |
|---|---|
| Transportation | Vehicle type, fuel type, travel distance |
| Electricity | Electricity consumption, renewable energy usage |
| Food | Food habits, food type, dairy consumption |
| Lifestyle | Lifestyle activity level |

The selected inputs are combined to estimate the user's overall carbon footprint.

> **Note:** CarbonTrack provides estimated emissions for educational and personal tracking purposes. Actual emissions may vary depending on energy sources, travel conditions, individual consumption, and other environmental factors.

## 🔐 Security Implementation

The application incorporates:

- JWT-based authentication
- Password hashing with bcryptjs
- Protected API routes
- Authentication middleware
- User-specific database records
- Input validation
- Environment-based configuration
- Sensitive credentials excluded from GitHub

## 🔗 API Endpoints

| Module | Method | Endpoint |
|---|---|---|
| Register | POST | `/api/auth/register` |
| Login | POST | `/api/auth/login` |
| Carbon Calculator | POST | `/api/carbon` |
| Dashboard | GET | `/api/dashboard` |
| History | GET | `/api/history` |
| Profile | GET | `/api/profile` |
| Update Profile | PUT | `/api/profile` |
| Change Password | PUT | `/api/profile/password` |
| Reports | GET | `/api/reports` |
| Health Check | GET | `/api/health` |

## ⚙️ Local Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/abhinayakuchi-source/cloud-based-Personal-Carbon-Footprint-Tracker.git
```

### 2. Navigate to the Project

```bash
cd cloud-based-Personal-Carbon-Footprint-Tracker
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
MONGODB_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

### 5. Start the Backend

```bash
npm start
```

For development:

```bash
npm run dev
```

Backend URL:

```text
http://localhost:5000
```

### 6. Open the Frontend

Open `frontend/index.html` in your web browser.

**Important:** Configure the frontend API base URL to point to your local backend when running locally.

## 🧪 Testing & Validation

The application can be tested across the following areas:

- User registration and login
- JWT authentication
- Password hashing
- Carbon emission calculations
- Carbon record creation
- MongoDB data storage
- Dashboard analytics
- Category-wise breakdown
- Monthly emission trends
- History filtering
- Profile updates
- Password changes
- Reports and recommendations
- API health checks
- Cloud database connectivity
- Live application deployment

## 🚀 Live Deployment

CarbonTrack is deployed using cloud services.

| Component | Platform | Link |
|---|---|---|
| Frontend | Netlify | [Open Application](https://carbontrack-platform.netlify.app/) |
| Backend | Render | [Open Backend API](https://carbontrack-api-p2lz.onrender.com/) |
| Database | MongoDB Atlas | Cloud-hosted database |
| Source Code | GitHub | [View Repository](https://github.com/abhinayakuchi-source/cloud-based-Personal-Carbon-Footprint-Tracker) |

## 🔮 Future Enhancements

- Machine learning-based carbon footprint prediction
- Next-month emission forecasting
- Advanced personalized recommendations
- PDF report generation
- CSV report export
- Admin analytics dashboard
- Additional emission categories
- Advanced data visualization
- Sustainability challenges
- Achievement and reward system
- Environmental awareness content
- Production monitoring
- Improved mobile experience

## 🎓 Academic & Technical Learning Outcomes

This project demonstrates practical implementation of:

- Cloud Computing
- Full-Stack Web Development
- REST API Development
- Database Management
- MongoDB Atlas
- Authentication and Authorization
- Data Analytics
- Data Visualization
- Software Architecture
- Cloud Application Deployment
- Git and GitHub
- Secure Web Application Development

## 💼 Resume Description

**CarbonTrack – Cloud-Based Personal Carbon Footprint Tracking and Analytics Platform**

Developed a full-stack cloud-based platform that enables users to calculate, track, analyze, and monitor personal carbon emissions across transportation, electricity, food, and lifestyle categories. Implemented JWT authentication, bcrypt password hashing, MongoDB Atlas cloud storage, interactive Chart.js dashboards, historical analytics, personal carbon goals, reports, and sustainability recommendations. Deployed the application using Netlify, Render, and MongoDB Atlas.

## 👩‍💻 Developer

**Abhinaya Kuchi**

B.Tech – Artificial Intelligence & Data Science

<p align="left">
  <a href="https://abhinayakuchi-source.github.io/kuchi-abhinaya-portfolio/">
    <img src="https://img.shields.io/badge/Portfolio-Visit-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/abhinaya-kuchi/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/abhinayakuchi-source">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

## 📜 License

This project is developed for educational, academic, portfolio, and demonstration purposes.

## ⭐ Support

If you find CarbonTrack interesting, consider giving this repository a ⭐ on GitHub.

<p align="center">
  <strong>🌱 CarbonTrack</strong>
  <br/>
  Track Your Footprint • Understand Your Impact • Build a Sustainable Future
</p>
