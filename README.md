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

---

## 🏗️ System Architecture

CarbonTrack follows a modular three-tier architecture that separates the presentation layer, application logic, and cloud database.

```mermaid
flowchart TB
    USER(["👤 USER"])

    subgraph PRESENTATION["PRESENTATION LAYER — FRONTEND"]
        direction TB
        UI["Web Application<br/>HTML5 · CSS3 · Bootstrap 5"]
        AUTH_UI["Authentication Interface<br/>Login · Registration · Profile"]
        INPUT["Carbon Input Interface<br/>Transportation · Electricity<br/>Food · Lifestyle"]
        DASH["Analytics Interface<br/>Dashboard · History · Reports"]
        VIS["Chart.js Visualizations<br/>Trends · Comparisons · Insights"]
    end

    subgraph APPLICATION["APPLICATION LAYER — BACKEND"]
        direction TB
        API["REST API<br/>Node.js · Express.js"]
        ROUTER["API Routing Layer<br/>Request Handling"]
        MIDDLE["Authentication Middleware<br/>JWT Verification"]
        CTRL["Controller Layer<br/>Authentication · Carbon<br/>Dashboard · History · Reports"]
        SERVICE["Business Logic Layer<br/>Carbon Calculation<br/>Analytics · Recommendations"]
        VALID["Validation & Error Handling<br/>Input Validation · Error Middleware"]
    end

    subgraph DATA["DATA LAYER — CLOUD DATABASE"]
        direction TB
        MONGO["MongoDB Atlas<br/>Cloud Database"]
        USER_MODEL["User Model"]
        CARBON_MODEL["Carbon Record Model"]
        GOAL_MODEL["Goal Model"]
        REC_MODEL["Recommendation Model"]
    end

    USER --> UI
    UI --> AUTH_UI
    UI --> INPUT
    UI --> DASH
    DASH --> VIS

    AUTH_UI --> API
    INPUT --> API
    DASH --> API

    API --> ROUTER
    ROUTER --> MIDDLE
    MIDDLE --> CTRL
    CTRL --> VALID
    VALID --> SERVICE

    SERVICE <--> MONGO
    MONGO --- USER_MODEL
    MONGO --- CARBON_MODEL
    MONGO --- GOAL_MODEL
    MONGO --- REC_MODEL

    SERVICE --> CTRL
    CTRL --> API
    API --> VIS
    VIS --> USER
```

### Architecture Responsibilities

| Layer | Components | Responsibility |
|---|---|---|
| Presentation | HTML, CSS, Bootstrap, JavaScript | User interaction and interface rendering |
| API Communication | REST API, HTTP requests | Transfers data between frontend and backend |
| Authentication | JWT, bcryptjs, middleware | User authentication and access protection |
| Application Logic | Controllers and services | Carbon calculations and business operations |
| Data Management | Mongoose models | Database interaction and data organization |
| Cloud Storage | MongoDB Atlas | Persistent storage of application records |
| Visualization | Chart.js | Displays emission analytics and trends |

---

## 🔄 Application Workflow & Data Processing

CarbonTrack follows a structured data-processing workflow, beginning with user authentication and ending with personalized analytics and sustainability recommendations.

```mermaid
flowchart TD
    START(["START"])

    AUTH{"User Authenticated?"}

    REGISTER["User Registration / Login"]
    JWT["JWT Token Generation<br/>Password Verification"]

    PROFILE["Load User Profile"]

    INPUT["Enter Activity Information"]

    CATEGORY{"Select Emission Category"}

    TRANSPORT["Transportation Inputs<br/>Vehicle Type · Fuel · Distance"]
    ELECTRIC["Electricity Inputs<br/>Consumption · Renewable Usage"]
    FOOD["Food Inputs<br/>Diet · Dairy Consumption"]
    LIFESTYLE["Lifestyle Inputs<br/>Activity Level"]

    VALIDATE["Validate Input Data"]

    CALCULATE["Carbon Calculation Engine<br/>Apply Category-Specific<br/>Emission Factors"]

    TOTAL["Calculate Total Estimated<br/>Carbon Footprint"]

    STORE["Save Carbon Record<br/>in MongoDB Atlas"]

    ANALYTICS["Retrieve Historical Records<br/>and Aggregate Emissions"]

    DASHBOARD["Generate Dashboard Metrics<br/>Daily · Weekly · Monthly"]

    INSIGHTS["Category Analysis<br/>Trends · Comparisons"]

    GOALS["Evaluate Monthly<br/>Carbon Reduction Goals"]

    RECOMMEND["Generate Sustainability<br/>Recommendations"]

    REPORT["Generate Carbon Reports<br/>and Visualizations"]

    END(["USER VIEWS RESULTS"])

    START --> AUTH
    AUTH -- No --> REGISTER
    REGISTER --> JWT
    AUTH -- Yes --> PROFILE
    JWT --> PROFILE

    PROFILE --> INPUT
    INPUT --> CATEGORY

    CATEGORY --> TRANSPORT
    CATEGORY --> ELECTRIC
    CATEGORY --> FOOD
    CATEGORY --> LIFESTYLE

    TRANSPORT --> VALIDATE
    ELECTRIC --> VALIDATE
    FOOD --> VALIDATE
    LIFESTYLE --> VALIDATE

    VALIDATE --> CALCULATE
    CALCULATE --> TOTAL
    TOTAL --> STORE

    STORE --> ANALYTICS
    ANALYTICS --> DASHBOARD
    DASHBOARD --> INSIGHTS

    INSIGHTS --> GOALS
    GOALS --> RECOMMEND
    RECOMMEND --> REPORT
    REPORT --> END
```

### Data Processing Stages

| Stage | Processing | Output |
|---|---|---|
| 1. Authentication | Verify user credentials | Authenticated user |
| 2. Input Collection | Collect activity information | User activity data |
| 3. Validation | Validate submitted inputs | Validated activity data |
| 4. Calculation | Apply emission factors | Estimated CO₂e |
| 5. Storage | Save calculation records | MongoDB documents |
| 6. Analytics | Aggregate historical records | Category and period metrics |
| 7. Goal Evaluation | Compare emissions with targets | Goal progress |
| 8. Recommendations | Analyze emission categories | Sustainability suggestions |
| 9. Reporting | Prepare summaries and charts | User-facing reports |

---

## ☁️ Cloud Deployment Architecture

CarbonTrack uses a distributed cloud deployment model with independent frontend hosting, backend hosting, and managed database services.

### Cloud Infrastructure

```mermaid
flowchart TB
    USER(["🌍 INTERNET USERS"])

    subgraph CLIENT["CLIENT ENVIRONMENT"]
        BROWSER["Web Browser<br/>Desktop · Tablet · Mobile"]
        FRONT["Frontend Application<br/>HTML5 · CSS3 · JavaScript<br/>Bootstrap · Chart.js"]
    end

    subgraph NETLIFY["FRONTEND HOSTING — NETLIFY"]
        HOST["Static Website Hosting"]
        ASSETS["Frontend Assets<br/>HTML · CSS · JS"]
    end

    subgraph RENDER["BACKEND HOSTING — RENDER"]
        SERVER["Node.js Runtime"]
        EXPRESS["Express.js REST API"]
        AUTH["JWT Authentication<br/>Authorization Middleware"]
        LOGIC["Controllers & Services<br/>Carbon Calculation<br/>Analytics · Reports"]
        CONFIG["Environment Configuration<br/>Database URI · JWT Secret"]
    end

    subgraph ATLAS["DATABASE HOSTING — MONGODB ATLAS"]
        DB["Managed MongoDB Cluster"]
        USERS["User Collection"]
        RECORDS["Carbon Records Collection"]
        GOALS["Goals Collection"]
        RECOMMENDATIONS["Recommendations Collection"]
    end

    USER --> BROWSER
    BROWSER --> HOST
    HOST --> ASSETS
    ASSETS --> FRONT

    FRONT <-->|HTTPS / REST API| EXPRESS

    SERVER --> EXPRESS
    EXPRESS --> AUTH
    AUTH --> LOGIC
    CONFIG --> SERVER

    LOGIC <-->|Mongoose / MongoDB Connection| DB

    DB --- USERS
    DB --- RECORDS
    DB --- GOALS
    DB --- RECOMMENDATIONS
```

### Cloud Deployment Responsibilities

| Cloud Service | Deployment Component | Technical Purpose |
|---|---|---|
| Netlify | Frontend | Hosts the public web application |
| Render | Backend | Runs the Node.js and Express.js API |
| MongoDB Atlas | Database | Provides managed cloud data storage |
| GitHub | Source Repository | Stores and manages project source code |

### Cloud Communication Flow

1. Users access CarbonTrack through the Netlify-hosted frontend.
2. The frontend sends API requests to the Render-hosted backend using HTTPS.
3. Express.js routes incoming requests to the appropriate application controllers.
4. Authentication middleware verifies protected requests.
5. Controllers and services process application logic.
6. Mongoose communicates with MongoDB Atlas to retrieve or store records.
7. The backend returns JSON responses to the frontend.
8. JavaScript updates dashboard information and Chart.js visualizations.

---

## 🔐 Authentication & Data Security Flow

```mermaid
flowchart TD
    USER(["USER"])
    LOGIN["Submit Login Credentials"]
    API["Authentication API"]
    FIND["Retrieve User from MongoDB"]
    CHECK["Compare Password<br/>using bcryptjs"]
    VALID{"Credentials Valid?"}
    TOKEN["Generate JWT"]
    RESPONSE["Return Authentication Response"]
    ACCESS["Access Protected API"]
    VERIFY["JWT Authentication Middleware"]
    ALLOW{"Token Valid?"}
    DENY["Reject Unauthorized Request"]
    DATA["Process Authorized Request"]

    USER --> LOGIN
    LOGIN --> API
    API --> FIND
    FIND --> CHECK
    CHECK --> VALID

    VALID -- No --> RESPONSE
    VALID -- Yes --> TOKEN
    TOKEN --> RESPONSE
    RESPONSE --> ACCESS
    ACCESS --> VERIFY
    VERIFY --> ALLOW

    ALLOW -- No --> DENY
    ALLOW -- Yes --> DATA
```

### Security Mechanisms

- bcryptjs for password hashing.
- JWT for authenticated sessions.
- Middleware for protected API access.
- User-specific database queries.
- Environment variables for sensitive configuration.
- Input validation and error handling.

---

## 📦 Database Architecture

CarbonTrack uses MongoDB Atlas as its cloud-hosted NoSQL database, with Mongoose models organizing application data.

```mermaid
flowchart TB
    APP["CarbonTrack Backend"]

    subgraph DB["MONGODB ATLAS"]
        USER["User Model<br/>Account · Credentials · Profile"]
        CARBON["CarbonRecord Model<br/>Category · Emissions · Date"]
        GOAL["Goal Model<br/>Monthly Target · Progress"]
        REC["Recommendation Model<br/>Category · Suggestions"]
    end

    APP --> USER
    APP --> CARBON
    APP --> GOAL
    APP --> REC

    USER -. "User-specific association" .-> CARBON
    USER -. "User-specific association" .-> GOAL
    USER -. "User-specific association" .-> REC
```

### Database Model Responsibilities

| Model | Stored Information |
|---|---|
| User | Account details, credentials, profile information |
| CarbonRecord | Activity inputs, emission values, calculation dates |
| Goal | Personal carbon targets and progress |
| Recommendation | Sustainability recommendation information |

---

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

---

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

---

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

---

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

---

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

---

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

---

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

---

## 🚀 Live Deployment

CarbonTrack is deployed using cloud services.

| Component | Platform | Link |
|---|---|---|
| Frontend | Netlify | [Open Application](https://carbontrack-platform.netlify.app/) |
| Backend | Render | [Open Backend API](https://carbontrack-api-p2lz.onrender.com/) |
| Database | MongoDB Atlas | Cloud-hosted database |
| Source Code | GitHub | [View Repository](https://github.com/abhinayakuchi-source/cloud-based-Personal-Carbon-Footprint-Tracker) |

---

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

---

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

---

## 💼 Resume Description

**CarbonTrack – Cloud-Based Personal Carbon Footprint Tracking and Analytics Platform**

Developed a full-stack cloud-based platform that enables users to calculate, track, analyze, and monitor personal carbon emissions across transportation, electricity, food, and lifestyle categories. Implemented JWT authentication, bcrypt password hashing, MongoDB Atlas cloud storage, interactive Chart.js dashboards, historical analytics, personal carbon goals, reports, and sustainability recommendations. Deployed the application using Netlify, Render, and MongoDB Atlas.

---

## 👩‍💻 Developer

**Abhinaya Kuchi**

B.Tech – Artificial Intelligence & Data Science

<p align="center">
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

---

## 📜 License

This project is developed for educational, academic, portfolio, and demonstration purposes.

## ⭐ Support

If you find CarbonTrack interesting, consider giving this repository a ⭐ on GitHub.

<p align="center">
  <strong>🌱 CarbonTrack</strong>
  <br/>
  Track Your Footprint • Understand Your Impact • Build a Sustainable Future
</p>
