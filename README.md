# Water Station Admin Dashboard

A comprehensive Flutter web application for managing water distribution systems across multiple districts in Iloilo City. This system enables federated governance with role-based access control for effective water station management, compliance tracking, and demand planning.

---

## System Overview

The Water Station Admin Dashboard is a multi-user platform designed to manage water distribution infrastructure across 7 districts of Iloilo City. It uses **Firebase** for authentication and real-time data management, with **Flutter** for cross-platform UI.

**Key Features:**
- Role-based access control (4 user types)
- Real-time demand forecasting with confidence intervals
- Safety stock optimization and reorder point calculations
- Compliance tracking and file management
- Inspection scheduling and reporting
- Multi-district station management
- Interactive heat maps and analytics

---

## User Roles & Responsibilities

### 1. **Federated President** (System Administrator)

**Access Level:** Full system access across all districts

**Primary Responsibilities:**
- **Dashboard Overview**: View system-wide analytics
  - Total water demand forecast (47.9 m³ next month, 1012 m³ annually)
  - Top-performing districts and growth trends
  - Overall demand stability metrics
  
- **Water Stations Management**
  - View all registered water stations across all 7 districts
  - Approve new station registrations
  - Monitor station compliance status
  - Track station location and capacity
  
- **District Management**
  - Assign/manage District Presidents for each district
  - Authorize new district administrators
  - Monitor district-level performance
  
- **Compliance Oversight**
  - Review compliance submissions from all districts
  - Approve, reject, or request modifications
  - Track compliance rates across districts
  - Generate compliance reports
  
- **Demand Planning**
  - Access 12-month demand forecasts
  - Review demand variability metrics
  - Monitor safety stock recommendations
  - Access confidence intervals for planning

**Dashboard Sections:**
```
- Dashboard (Overview)
- Water Stations (Registry & Filter by District)
- District Presidents (Manage assignments)
- Compliance (All districts)
- Recommendations (Demand Planning)
```

---

### 2. **District President** (District Administrator)

**Access Level:** Limited to assigned district only

**Primary Responsibilities:**
- **Dashboard Overview**: View district-specific analytics
  - Current month forecast vs. actual consumption
  - Station growth trends
  - Demand variability for your district
  
- **Water Stations Management**
  - View all stations in your district
  - Approve station operator registrations
  - Monitor individual station compliance
  - Assign inspectors to stations
  
- **Compliance Management**
  - Review compliance submissions from station owners
  - Approve or request modifications for pending items
  - Track compliance status by station
  - Monitor document validity periods
  
- **Demand Planning** (District-Level)
  - View demand variability (CV - Coefficient of Variation)
  - Review safety stock recommendations
  - Monitor reorder points
  - Track monthly trends (actual vs. forecast)

**Dashboard Sections:**
```
- Dashboard (District Overview)
- Water Stations (Your district only)
- Compliance (Your district only)
- Recommendations (Your district forecast)
- Profile & Settings
```

**Restrictions:**
- Cannot see other districts
- Cannot approve stations (only forward to Federated President)
- Cannot manage other district presidents

---

### 3. **CHO** (Chief Health Officer / LGU)

**Access Level:** Health compliance and inspection oversight

**Primary Responsibilities:**
- **Compliance Monitoring**
  - Review water quality compliance documents
  - Track health certifications
  - Monitor sanitation standards compliance
  - Review inspection reports
  
- **Inspector Management**
  - Assign inspectors to conduct station inspections
  - Review inspection findings
  - Track inspection schedules
  - Generate inspection reports
  
- **Water Quality Oversight**
  - Monitor water quality test results
  - Track certification validity
  - Identify non-compliant stations
  - Schedule follow-up inspections
  
- **Reporting**
  - Generate compliance status reports
  - Document health violations
  - Create statistical health compliance summaries

**Dashboard Sections:**
```
- Dashboard (Compliance Overview)
- Water Stations (Filter by compliance status)
- Inspector Schedule (Manage inspection assignments)
- Inspection Reports
- Water Quality Records
- Settings
```

---

### 4. **Inspector** (Field Inspector)

**Access Level:** Inspection and reporting functions

**Primary Responsibilities:**
- **Inspection Scheduling**
  - View assigned inspection schedule
  - Filter by date (Today, This Week, This Month)
  - Accept or decline assignments
  
- **Field Inspections**
  - Conduct physical inspections of stations
  - Record inspection findings
  - Take photos/documents as evidence
  - Fill checklists (Water quality, Facilities, Safety)
  - Document violations
  
- **Inspection Reporting**
  - Submit inspection reports
  - Upload supporting documents
  - Record observations and recommendations
  - Flag high-priority issues
  
- **Dashboard**
  - View inspection statistics
  - Track completion rates
  - Monitor assigned stations
  - See inspection history

**Dashboard Sections:**
```
- Dashboard (Personal Statistics)
- Inspection Schedule (Assigned jobs)
- Inspection Reports (Submitted)
- Station Details (For assigned stations)
- Profile
```

---

## System Features by User Type

### Demand Planning & Forecasting (Federated, District Presidents)

**What is it?**
Advanced analytics showing water demand patterns and predictions.

**Key Metrics:**
```
┌─────────────────────────────────────────┐
│ Demand Planning Metrics Card            │
├─────────────────────────────────────────┤
│ • Demand Variability: Low (CV: 0.25)    │
│   - CV < 0.30 = Green (Stable)          │
│   - CV 0.30-0.60 = Yellow (Moderate)    │
│   - CV > 0.60 = Red (High volatility)   │
│                                         │
│ • 95% Confidence Interval (Next Month)  │
│   - Lower: 450 m³ (Worst case)          │
│   - Upper: 590 m³ (Best case)           │
│                                         │
│ • Safety Stock Buffer: 85 m³            │
│   - Keep extra inventory for spikes     │
│                                         │
│ • Reorder Point: 250 m³                 │
│   - Order when inventory drops here     │
└─────────────────────────────────────────┘
```

**How to Use:**
1. **Read Demand Variability**: 
   - Green = Reduce buffer stock, forecast is reliable
   - Yellow = Maintain current safety stock
   - Red = Increase safety stock, investigate causes

2. **Use Confidence Intervals**:
   - Plan for worst case (lower bound)
   - Prepare resources for best case (upper bound)

3. **Apply Reorder Point**:
   - Automate ordering when inventory reaches this level
   - Prevents emergency orders

---

## Monthly Workflow by Role

### For Federated President:
```
Week 1: Review system-wide compliance (all districts)
        |→ Approve pending stations
        |→ Check demand planners

Week 2: Monitor water station registrations
        |→ Approve/reject new stations
        |→ Assign district presidents if needed

Week 3: Review demand planning metrics
        |→ Check forecast accuracy
        |→ Identify anomalies

Week 4: Generate reports
        |→ Compliance summary
        |→ Growth trends
```

### For District President:
```
Week 1: Review district compliance items
        |→ Approve local submissions
        |→ Forward to federated if needed

Week 2: Monitor your stations
        |→ Check compliance status
        |→ Assign inspections

Week 3: Review operational metrics
        |→ Check demand trends
        |→ Review safety stock levels

Week 4: Plan next month
        |→ Evaluate demand forecasts
        |→ Adjust ordering if needed
```

### For CHO:
```
Week 1: Schedule inspections
        |→ Assign inspectors to stations
        |→ Set inspection dates

Week 2: Review submission queue
        |→ Check pending documents
        |→ Request additional info if needed

Week 3: Monitor inspection progress
        |→ Review submitted reports
        |→ Track completion rates

Week 4: Generate health reports
        |→ Summarize compliance findings
        |→ Identify problem areas
```

### For Inspector:
```
Daily:  Check assigned inspections for today
        |→ Prepare inspection materials
        |→ Conduct field visits

Weekly: Submit inspection reports
        |→ Upload documentation
        |→ Note findings

Monthly: Review your statistics
         |→ Track completion rate
         |→ Review feedback
```

---

## Technical Architecture

### Technology Stack:
- **Frontend**: Flutter (Web, Mobile, Desktop compatible)
- **Backend**: Firebase (Authentication, Firestore Database)
- **Real-time Data**: Firestore
- **Authentication**: Firebase Auth + Custom role management
- **Maps**: Flutter Map with OpenStreetMap
- **Charts**: charts_flutter library
- **Notifications**: Firebase Cloud Messaging (FCM)

### Data Storage:
- **Users Collection**: User accounts with role information
- **Station Owners Collection**: Water station operators
- **Districts Collection**: District information and presidents
- **Compliance Collections**: Station compliance documents
- **Inspections Collection**: Inspection records
- **Demand Planning**: Monthly/annual demand metrics

---

## Districts Served

The system manages water stations across 7 districts of Iloilo City:
1. **Arevalo** (Highest demand growth)
2. **Jaro**
3. **City Proper**
4. **Molo**
5. **Lapuz**
6. **La Paz**
7. **Mandurriao**

---

## Getting Started (For Developers)

### Prerequisites:
- Flutter SDK (latest)
- Firebase project setup
- .env file with API credentials

### Installation:
```bash
flutter pub get
flutter run -d web  # For web
flutter run -d chrome  # For Chrome
```

### Project Structure:
```
lib/
├── federated/          # Federated president dashboards
├── district/           # District president dashboards
├── LGU/                # CHO/Health officer screens
├── inspector/          # Inspector app screens
├── services/           # Firebase & backend services
├── utils/              # Helper functions
├── auth_wrapper.dart   # Route based on user role
└── main.dart           # App entry point
```

---

## Key Insights for Users

### Water Demand:
- Current growth trend: **+182.8%** (Arevalo district)
- Monthly consumption pattern: Growing trend
- Annual outlook: 1012 m³ forecasted for full year

### Safety Stock Strategy:
- **Low variability stations**: Can reduce buffer (free up capital)
- **High variability stations**: Need larger buffer (prevent stockouts)
- **Reorder frequency**: Based on demand variability and service level

### Compliance Tracking:
- Status levels: Pending → Approved/Rejected
- Document validity tracked with expiration dates
- District and Federated level approvals required

---

## Contact & Support
For technical issues or questions about specific roles, contact the system administrator (Federated President account holder).

---

**Last Updated**: February 2026
**Version**: 1.0 with Demand Planning
