# Integrated-Campus-System
A Systems Analysis &amp; Design report for an Integrated Campus System uniting fragmented university portals, campus announcements, real-time scooter parking monitoring/prediction, and live store status tracking—complete with DFDs, ERD/3NF, and UML diagrams.

**System Analysis and Design — Group 8 Final Report**

### Team Members
* `B114020008` Hao-Lun Lin (林澔侖)
* `B114020011` Yu-Cheng Chang (張宇承)
* `B114020019` Shih-Chuan Tung (董世詮)
* `B114020023` Ching-Tang Fang (方敬棠)
* `B114020024` Chang-En Wu (吳長恩)
* `B114020045` Tsung-Lin Wu (吳宗霖)

---

## 1. Project Overview

### 1.1 Motivation

University students frequently need to handle administrative tasks and access campus information online. We developed this system to solve three core pain points:

1. **Fragmented Systems:** Campus services are scattered across different departments, forcing students to rely on Google searches to locate the right portal.
2. **Unclear Functionality:** Even after finding a system, ambiguous interfaces often leave students unsure how to use it.
3. **Missed Announcements:** The lack of a centralized announcement hub causes students to miss critical notices from specific campus offices, potentially affecting their rights and schedules.

### 1.2 System Users

1. **Students** (primary beneficiaries)
2. **Campus Administrative Units** (e.g., Office of Student Affairs)
3. **Faculty / Teachers**
4. **Campus Vendors / Stores**
5. **System Administrators**

### 1.3 Core Modules & Expected Processes

1. **Legacy System Integration:** Consolidates fragmented campus systems (leave requests, course selection, dormitories, online courses) and departmental announcements into a single unified portal.
2. **Parking Space Management System:** Addresses severe motorcycle parking shortages (e.g., at NSYSU) by collecting real-time occupancy data from lot detection sensors. It displays available spaces with intuitive status lights (**Green** = sufficient spaces, **Red** = low availability + nearby lot recommendations) and uses historical data to forecast future availability by time slot.
3. **Campus Store Management System:** Provides a centralized directory of campus stores. Vendors upload fixed operating hours, use a **check-in/check-out** mechanism to toggle real-time status ("Open" vs. "Closed"), and post **temporary announcements** for special events (e.g., typhoon closures or modified hours).

### 1.4 Expected Contributions

* **Higher Efficiency:** Streamlines administrative workflows through a single entry point.
* **Better User Experience:** Offers a unified, intuitive interface.
* **Improved Communication:** Ensures campus-wide announcements reach users reliably.

---

## 2. Event Table

### 2.1 Integrated System

| Event | Trigger | Source | Activity | Response | Destination |
| :--- | :--- | :--- | :--- | :--- | :--- |
| User registers account | User data | User | Enter basic profile info | Registration page | User |
| User logs in | Credentials | User | Verify login credentials | Homepage | User |
| User logs out | Logout request | User | Terminate session | Homepage | User |
| User changes password | New password | User | Enter and update password | User profile page | User |
| User links school account | School account | User | Enter school account info | User profile page | System |
| Integrate legacy systems | Legacy system data | System | Import and integrate fragmented campus systems | Homepage | System |
| Integrate campus announcements | Announcement data | System | Fetch and consolidate departmental notices | Homepage | System |

### 2.2 Parking Space Management System

| Event | Trigger | Source | Activity | Response | Destination |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Collect parking data | Parking data | System | Gather occupancy data from each parking lot | Upload to system database | System |
| Refresh data periodically | Parking data | System | Periodically refresh and display latest status | Parking system homepage | User |
| Recommend nearby lots | Low-space alert | System | Recommend nearby lots with available spaces | Recommended lot list | User |
| Visualize occupancy data | Remaining space count | System | Convert remaining count into status indicator lights | Status indicator lights | User |
| Forecast parking availability | Historical parking data | System | Predict available spaces per time slot | Parking forecast list | User |
| Search parking lots | Parking lot criteria | User | Query parking lots matching criteria | Matching parking lots | User |

### 2.3 Campus Store Management System

| Event | Trigger | Source | Activity | Response | Destination |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Add store info | Store data | User (Vendor) | Upload new store details | Store profile page | User |
| Update store info | Store data | User (Vendor) | Update existing store details | Store profile page | User |
| Announce business hours | All business hours | System | Display standard operating hours for all stores | Store system homepage | User |
| Update operating status | Operating status | User (Vendor) | Check in/out to toggle open/closed status | Store system homepage | User |
| Post temporary notice | Temporary notice | User (Vendor) | Upload ad-hoc notices for special situations | Store system homepage | User |
| Query store info | Search criteria | User | Search stores by product category, price, etc. | Matching store details | User |

---

## 3. Process Flowcharts & Data Dictionaries

### 3.1 Parking Space Management System

```mermaid
flowchart TD
    A[/"Parking Lot Occupancy Data"/] --> B[/"Accumulated Parking Lot Occupancy Data"/]
    A --> C["Data Processing"]
    B --> D["Parking Space Prediction"]
    D --> E[/"Parking Space Prediction Results"/]
    C --> F{"Are parking spaces sufficient?"}
    F -- "No (N)" --> G[/"Display Red Light & Recommended Parking Lot List"/]
    F -- "Yes (Y)" --> H[/"Display Green Light & Estimated Remaining Spaces"/]
```

#### Process Description

| Item | Description |
| :--- | :--- |
| **Process Name** | Parking Space Management & Prediction Process |
| **Procedures & Rules** | 1. After receiving data from parking lots, the system processes or stores the data.<br>2. Check the remaining spaces in each lot and display them using status lights: **Red** indicates insufficient spaces (system recommends nearby lots with availability); **Green** displays the estimated remaining spaces.<br>3. Use accumulated historical data to forecast remaining spaces for future time slots. |
| **Input / Source** | Motorcycle occupancy data / Parking lot entry-exit detection system |
| **Output / Destination** | Parking lot availability list / Parking Management System homepage |

#### Data Dictionary (Parking UI Blueprint)

| ID | Name | Data Type (Length) | Key | Format / Rules / Range | Example |
| :---: | :--- | :--- | :---: | :--- | :--- |
| A | Parking Lot Name | `char(50)` | PK (`★`) | Any character format | NSYSU College of Management Parking Lot |
| B | Available / Total Spaces | `int(5)/int(5)` | | `0~99999` / `0~99999` | `99/150` |
| C | Lot Description | `char(500)` | | Any character format | 150 Motorcycle Spaces |
| D | Status | `char(3)` | | Open / Closed | Open |

### 3.2 Campus Store Management System

```mermaid
flowchart TD
    A[/"Store / Vendor"/] --> B["Data Upload / Update"]
    A --> C["Operating Status Update"]
    A --> D["Special Event Announcement"]
    B --> E[/"Operating Stores List"/]
    C --> F{"Currently Open?"}
    F -- "No (N)" --> G[/"Other Nearby Stores List"/]
    F -- "Yes (Y)" --> H[/"Store Product & Menu List"/]
    D --> I[/"Announcements"/]
```

#### Process Description

| Item | Description |
| :--- | :--- |
| **Process Name** | Campus Store Operation Process |
| **Procedures & Rules** | 1. Upon receiving updated or uploaded data from stores, the system updates store info including operating hours and business details.<br>2. Vendors check in/out during business hours to update their status. Clicking an **Open** store displays its products/services; clicking a **Closed** store recommends similar nearby stores.<br>3. During special circumstances (e.g., typhoons), vendors can post temporary notices regarding schedule changes, displayed on the store management homepage. |
| **Input / Source** | Store operating data / Store Management System vendor portal |
| **Output / Destination** | Store operating status / Store Management System homepage |

#### Data Dictionary (Store UI Blueprint)

| ID | Name | Data Type (Length) | Key | Format / Rules / Range | Example |
| :---: | :--- | :--- | :---: | :--- | :--- |
| A | Store Name | `char(10)` | PK (`★`) | Any character format | Wuling Campus Store |
| B | Business Type | `char(10)` | | Any character format | Retail Store |
| C | Operating Status | `char(3)` | | Open / Closed | Closed |
| D | Services / Items | `char(20)` | | Any character format | In-store Shopping |
| E | Business Hours | `char(15)` | | `Opening time:...` or `Closing time:...` | Opening time: 07:00 |

---

## 4. Data Flow Diagrams (DFD) & Structure Chart

### 4.1 Process Grouping & Level 1 DFD

> **Legend for Data Flow Matrices:**
> * `→` (Data Store / Entity $\rightarrow$ System)
> * `←` (System $\rightarrow$ Data Store / Entity)
> * `↔` (Bidirectional flow between System and Data Store / Entity)

#### 1.0 Student Leave Application & Record Management

| Process | Leave Related Data | Student Basic Data | Student | Campus Unit | Teacher |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Leave Processing | `↔` | `→` | `↔` | `↔` | `↔` |

```mermaid
flowchart LR
    S["Student"] <--> P1("1.0 Leave Processing")
    CU["Campus Unit"] <--> P1
    T["Teacher"] <--> P1
    DS1[("Student Basic Data")] --> P1
    P1 <--> DS2[("Leave Related Data")]
```

#### 2.0 Student Course Selection Management

| Process | Course Selection Data | Online Course Data | Student Basic Data | Student | Campus Unit | Teacher |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Course Selection Processing | `↔` | `→` | `→` | `↔` | `↔` | `↔` |

```mermaid
flowchart LR
    S["Student"] <--> P2("2.0 Course Selection Processing")
    CU["Campus Unit"] <--> P2
    T["Teacher"] <--> P2
    P2 <--> DS1[("Course Selection Data")]
    DS2[("Online Course Data")] --> P2
    DS3[("Student Basic Data")] --> P2
```

#### 3.0 Student Dormitory Application Management

| Process | Dormitory Related Data | Student Basic Data | Student | Campus Unit |
| :--- | :---: | :---: | :---: | :---: |
| Dormitory Application Processing | `↔` | `→` | `↔` | `↔` |

```mermaid
flowchart LR
    S["Student"] <--> P3("3.0 Dormitory Application Processing")
    CU["Campus Unit"] <--> P3
    P3 <--> DS1[("Dormitory Related Data")]
    DS2[("Student Basic Data")] --> P3
```

#### 4.0 Online Course Information Management

| Process | Online Course Related Data | Student Basic Data | Student | Campus Unit | Teacher |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Online Course Processing | `↔` | `→` | `↔` | `↔` | `↔` |

```mermaid
flowchart LR
    S["Student"] <--> P4("4.0 Online Course Processing")
    CU["Campus Unit"] <--> P4
    T["Teacher"] <--> P4
    P4 <--> DS1[("Online Course Related Data")]
    DS2[("Student Basic Data")] --> P4
```

#### 5.0 Campus Announcement Integration & Categorized Display Management

| Process | Campus Announcement Data | Campus Unit | User |
| :--- | :---: | :---: | :---: |
| Campus Announcement Processing | `↔` | `↔` | `←` |

```mermaid
flowchart LR
    CU["Campus Unit"] <--> P5("5.0 Campus Announcement Processing")
    P5 --> U["User"]
    P5 <--> DS1[("Campus Announcement Data")]
```

#### 6.0 Campus Motorcycle Parking Space Management

| Process | Parking Status Data | Historical Parking Data | Prediction Result Data | Parking Data Admin | Parking Detection System | User |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Data Collection & Real-time Update | `↔` | | | `↔` | `→` | `←` |
| Status Display & Light Evaluation | `↔` | | | | | `←` |
| Data Storage & Predictive Analysis | `→` | `→` | `↔` | `↔` | | `←` |
| **Motorcycle Parking Mgmt (Overall)** | `↔` | `→` | `↔` | `↔` | `→` | `←` |

```mermaid
flowchart LR
    PDS["Parking Detection System"] --> P6("6.0 Campus Motorcycle Parking Space Management")
    PDA["Parking Data Admin"] <--> P6
    P6 <--> DS1[("Parking Status Data")]
    DS2[("Historical Parking Data")] --> P6
    P6 <--> DS3[("Prediction Result Data")]
```

#### 7.0 Campus Store Management

| Process | Store List Data | Operating Status Data | Temporary Announcement Data | Services & Products Data | Store Basic Data | Store | User |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Store Info Creation & Maintenance | `↔` | | | `↔` | `↔` | `↔` | `←` |
| Operating Status Update | | `↔` | | | | `↔` | `←` |
| Temporary Announcement Processing | | | `↔` | | | `↔` | `←` |
| Service & Product Info Display | `→` | | | `→` | | `→` | `←` |
| **Campus Store Mgmt (Overall)** | `↔` | `↔` | `↔` | `↔` | `↔` | `↔` | `←` |

```mermaid
flowchart LR
    ST["Store / Vendor"] <--> P7("7.0 Campus Store Management")
    P7 <--> DS1[("Store List Data")]
    P7 <--> DS2[("Operating Status Data")]
    P7 <--> DS3[("Store Basic Data")]
    P7 <--> DS4[("Services & Products Data")]
    P7 <--> DS5[("Temporary Announcement Data")]
```

#### 8.0 Data & System Management

| Process | Member List Data | Push Notification Data | User Basic Data | User |
| :--- | :---: | :---: | :---: | :---: |
| User Account Permissions & Maintenance | `↔` | | `↔` | `↔` |
| Notification Push Processing | | `↔` | | `↔` |
| **Data & System Mgmt (Overall)** | `↔` | `↔` | `↔` | `↔` |

```mermaid
flowchart LR
    DS1[("Member List Data")] <--> P8("8.0 Data & System Management")
    DS2[("Push Notification Data")] <--> P8
    P8 <--> DS3[("User Basic Data")]
```

---

### 4.2 Level 0 DFD

*(Complete diagram including all 8 processes, external entities, and data stores)*

```mermaid
flowchart TB
    %% Central User Entity
    U["User"]

    %% Processes
    P1("1.0 Leave Processing")
    P2("2.0 Course Selection Processing")
    P3("3.0 Dormitory Application Processing")
    P4("4.0 Online Course Processing")
    P5("5.0 Campus Announcement Processing")
    P6("6.0 Campus Motorcycle Parking Space Mgmt")
    P7("7.0 Campus Store Management")
    P8("8.0 Data & System Management")

    %% External Entities
    CU["Campus Unit"]
    T["Teacher"]
    PDS["Parking Detection System"]
    PDA["Parking Data Admin"]
    ST["Store / Vendor"]

    %% Data Stores
    DS_Stu[("Student Basic Data")]
    DS_Leave[("Leave Related Data")]
    DS_Course[("Course Selection Data")]
    DS_Online[("Online Course Related Data")]
    DS_Dorm[("Dormitory Related Data")]
    DS_Ann[("Campus Announcement Data")]
    DS_ParkStat[("Parking Status Data")]
    DS_ParkHist[("Historical Parking Data")]
    DS_ParkPred[("Prediction Result Data")]
    DS_StList[("Store List Data")]
    DS_StStat[("Operating Status Data")]
    DS_StBasic[("Store Basic Data")]
    DS_StProd[("Services & Products Data")]
    DS_StTemp[("Temporary Announcement Data")]
    DS_Mem[("Member List Data")]
    DS_Push[("Push Notification Data")]
    DS_UserBasic[("User Basic Data")]

    %% User Connections
    U <--> P1
    U <--> P2
    U <--> P3
    U <--> P4
    P5 --> U
    P6 --> U
    P7 --> U
    U <--> P8

    %% 1.0 Leave Processing
    CU <--> P1
    T <--> P1
    DS_Stu --> P1
    P1 <--> DS_Leave

    %% 2.0 Course Selection
    CU <--> P2
    T <--> P2
    DS_Stu --> P2
    DS_Online --> P2
    P2 <--> DS_Course

    %% 3.0 Dormitory
    CU <--> P3
    DS_Stu --> P3
    P3 <--> DS_Dorm

    %% 4.0 Online Courses
    CU <--> P4
    T <--> P4
    DS_Stu --> P4
    P4 <--> DS_Online

    %% 5.0 Announcements
    CU <--> P5
    P5 <--> DS_Ann

    %% 6.0 Parking Management
    PDS --> P6
    PDA <--> P6
    P6 <--> DS_ParkStat
    DS_ParkHist --> P6
    P6 <--> DS_ParkPred

    %% 7.0 Store Management
    ST <--> P7
    P7 <--> DS_StList
    P7 <--> DS_StStat
    P7 <--> DS_StBasic
    P7 <--> DS_StProd
    P7 <--> DS_StTemp

    %% 8.0 Data & System Mgmt
    DS_Mem <--> P8
    DS_Push <--> P8
    DS_UserBasic <--> P8
```

---

### 4.3 Structure Chart (Block Diagram)

*(Including Data Couples `○→` and Control Couples / Process End flags `●→`)*

```mermaid
flowchart TD
    Root["Integrated Campus System"]

    M1["1.0 Leave Processing"]
    M2["2.0 Course Selection Processing"]
    M3["3.0 Dormitory Application Processing"]
    M4["4.0 Online Course Processing"]
    M5["5.0 Campus Announcement Processing"]
    M6["6.0 Campus Motorcycle Parking Management"]
    M7["7.0 Campus Store Management"]
    M8["8.0 Data & System Management"]

    Root -- "○ Leave Related Data ↓<br/>● Process End ↑" --> M1
    Root -- "○ Course Selection Data ↓<br/>● Process End ↑" --> M2
    Root -- "○ Dormitory Related Data ↓<br/>● Process End ↑" --> M3
    Root -- "○ Online Course Related Data ↓<br/>● Process End ↑" --> M4
    Root -- "○ Campus Announcement Data ↓<br/>● Process End ↑" --> M5
    Root -- "○ Parking Lot Data ↓<br/>● Process End ↑" --> M6
    Root -- "○ Campus Store Data ↓<br/>● Process End ↑" --> M7
    Root -- "○ Push Notification Data ↓<br/>○ Member List Data ↓<br/>● Process End ↑" --> M8
```

| Function Module | Input | Process | Output |
| :--- | :--- | :--- | :--- |
| **1.0 Student Leave Management** | Leave related data | System processes leave information | Result returned to Leave Management System |
| **2.0 Student Course Selection Mgmt** | Course selection data | System processes course enrollment info | Result returned to Course Selection System |
| **3.0 Student Dormitory Application Mgmt** | Dormitory application data | System processes dormitory application data | Result returned to Dormitory Application System |
| **4.0 Online Course Info Management** | Online course related data | System processes online course data | Result returned to Online Course System |
| **5.0 Campus Announcement Integration Mgmt** | Campus announcement data | System processes announcement data | Result returned to Campus Announcement System |
| **6.0 Campus Parking Space Management** | Parking lot space data | System processes parking space data | Result returned to Parking Management System |
| **7.0 Campus Store Management** | Campus store related data | System processes store data | Result returned to Campus Store System |
| **8.0 Data & System Management** | Member list data, Push notification data | System processes member & push data | Result returned to Data Management System |

---

## 5. Entity-Relationship Diagram (ERD) & 3NF Schema

*(Example: Campus Motorcycle Parking Space Management System)*

### 5.1 ERD

```mermaid
erDiagram
    USER {
        char(10) user_id PK
        char(50) user_name
        char(30) account
        char(100) password
        char(100) email
    }

    PARKING_DETECTION_SYSTEM {
        char(5) system_id PK
        char(100) parking_name
    }

    PARKING_STATUS_DATA {
        char(5) system_id PK, FK
        datetime status_time PK
        int remain_park
    }

    PARKING_DATA_ADMIN {
        char(10) admin_id PK
        char(50) admin_name
        char(30) account
        char(100) password
        char(100) email
    }

    USER ||--o{ PARKING_STATUS_DATA : "views"
    PARKING_DETECTION_SYSTEM ||--|{ PARKING_STATUS_DATA : "uploads"
    PARKING_DATA_ADMIN ||--o{ PARKING_STATUS_DATA : "manages"
```

* **Entities:** `User`, `Parking_Status_Data`, `Parking_Detection_System`, `Parking_Data_Admin`.
* **Process Flow:**
  1. After logging in, users can view `Parking_Status_Data`.
  2. Parking space data is uploaded via `Parking_Detection_System` to display remaining spaces.
  3. When necessary, `Parking_Data_Admin` can manage parking data (e.g., add or remove space counts).

### 5.2 Relational Tables (3NF)

```mermaid
flowchart BT
    subgraph T1["User"]
        direction LR
        u1["<u>user_id</u>"] --- u2["user_name"] --- u3["account"] --- u4["password"] --- u5["email"]
    end

    subgraph T2["Parking_Detection_System"]
        direction LR
        p1["<u>system_id</u>"] --- p2["parking_name"]
    end

    subgraph T3["Parking_Status_Data"]
        direction LR
        s1["<u>system_id</u>"] --- s2["<u>status_time</u>"] --- s3["remain_park"]
    end

    subgraph T4["Parking_Data_Admin"]
        direction LR
        a1["<u>admin_id</u>"] --- a2["admin_name"] --- a3["account"] --- a4["password"] --- a5["email"]
    end

    s1 -->|"FK"| p1
```

* `User` (**user_id**, user_name, account, password, email)
* `Parking_Detection_System` (**system_id**, parking_name)
* `Parking_Status_Data` (**system_id** \[FK $\rightarrow$ `Parking_Detection_System.system_id`\], **status_time**, remain_park)
* `Parking_Data_Admin` (**admin_id**, admin_name, account, password, email)

### 5.3 Relational Data Dictionary

*(Input legend: `U` = User input, `S` = System generated)*

#### `User`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: | :---: |
| User ID | `user_id` | `Char` | 10 | 1 letter + 9 digits | `B000000001` | S | PK |
| User Name | `user_name` | `Char` | 50 | — | Xiao-Ming Wang | U | |
| Account | `account` | `Char` | 30 | — | `wangxiaoming123` | U | |
| Password | `password` | `Char` | 100 | — | `mypassword` | U | |
| Email | `email` | `Char` | 100 | — | `example@mail.com` | U | |

#### `Parking_Detection_System`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: | :---: |
| Parking Lot ID | `system_id` | `Char` | 5 | — | `016` | S | PK |
| Parking Lot Name | `parking_name` | `Char` | 100 | — | International Research Bldg. Motorcycle Lot | S | |

#### `Parking_Status_Data`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: | :---: |
| Parking Lot ID | `system_id` | `Char` | 5 | — | `016` | S | PK, FK $\rightarrow$ `Parking_Detection_System(system_id)` |
| Status Timestamp | `status_time` | `DATETIME` | — | `YYYY-MM-DD HH:MM:SS` | `2024-12-08 14:30:00` | S | PK |
| Est. Remaining Spaces | `remain_park` | `Int` | 5 | $\ge 0$ | `25` | S | |

#### `Parking_Data_Admin`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: | :---: |
| Admin ID | `admin_id` | `Char` | 10 | 1 letter + 9 digits | `P000000001` | S | PK |
| Admin Name | `admin_name` | `Char` | 50 | — | Xiao-Hua Li | U | |
| Account | `account` | `Char` | 30 | — | `admin_account` | U | |
| Password | `password` | `Char` | 100 | — | `admin_password` | U | |
| Email | `email` | `Char` | 100 | — | `admin@mail.com` | U | |

---

## 6. Use Case Specifications, Activity Diagrams & Use Case Diagrams

### 6.1 View Parking Lot Availability Status

* **Actor:** Campus Users (students, faculty, staff)
* **Goal:** Quickly check real-time availability across campus parking lots.
* **Precondition:** Valid and accurate parking occupancy data exists in the system.
* **Postcondition:** User successfully views parking lot status details, or receives a "No matching parking lots found" notice.

#### Sequence of Events

* **Normal Flow:**
  1. User logs in to the Campus Motorcycle Parking Management System.
  2. System displays basic info of all parking lots (name, total spaces, remaining spaces).
  3. User may select filter criteria (e.g., parking lot location).
  4. System displays the filtered list of matching parking lots.
  5. User successfully views the parking lot availability status.
* **Exception Flows:**
  1. **No matching parking lots:** System prompts "No matching parking lots" and suggests adjusting the filter criteria.
  2. **Invalid filter criteria:** System displays an error prompt and guides the user to correct it.

#### Activity Diagram — Parking Search

```mermaid
flowchart TD
    Start(("Start")) --> A["Campus user enters Motorcycle Parking Management System"]
    A --> B["System displays basic info of all parking lots"]
    B --> C{"Select filter criteria?"}
    C -- "No" --> D["User directly browses all parking lots"]
    C -- "Yes" --> E["User selects filter criteria (location, remaining spaces)"]
    E --> F["System displays filtered parking lot list"]
    F --> G{"Any matching parking lots?"}
    G -- "Yes" --> H["User clicks to view lot details"]
    H --> I["Display parking lot map & space distribution"]
    G -- "No" --> J["System prompts: No matching parking lots"]
    J --> K["Suggest user adjust filter criteria"]
    I --> M1{" "}
    K --> M1
    M1 --> M2{" "}
    D --> M2
    M2 --> L{"Error in filter criteria or operation?"}
    L -- "Yes" --> N["Display error prompt & guide correction"]
    N --> End(("End"))
    L -- "No" --> End
```

#### Use Case Diagram — Parking Search

```mermaid
flowchart TD
    Actor["Campus User"] --> UC1(["Enter Parking Status List Page"])
    UC1 -. "<<include>>" .-> UC2(["Filter Parking Lots"])
    UC1 -. "<<include>>" .-> UC3(["Browse Parking Lot Info"])
    UC2 -. "<<include>>" .-> UC4(["View Detailed Info"])
    UC3 -. "<<include>>" .-> UC4
    UC5(["No Results Prompt"]) -. "<<extend>>" .-> UC2
    UC6(["Error Prompt"]) -. "<<extend>>" .-> UC2
```

---

### 6.2 Query Store Operating Status

* **Actor:** Campus Users (students, faculty, staff)
* **Goal:** Quickly search for campus stores matching specific criteria (operating status, distance, services).
* **Precondition:** Valid and accurate store data exists in the system.
* **Postcondition:** User successfully views the filtered campus store list, or receives a "No matching stores found" notice.

#### Sequence of Events

* **Normal Flow:**
  1. User logs in to the Campus Store Management System and enters the "Store List" page.
  2. User browses basic info of all stores (e.g., name, operating status).
  3. User can click a store to view detailed info (e.g., distance, menu, business hours).
  4. If needed, user applies filter criteria (e.g., store type, operating status, distance, location).
  5. User successfully views the filtered campus store list and details.
* **Exception Flows:**
  1. **No matching stores:** System prompts "Unable to find matching stores" and suggests adjusting the filter criteria.
  2. **Invalid filter format (e.g., non-numeric distance):** System displays an error prompt and guides the user to correct the input.

#### Activity Diagram — Store Search

```mermaid
flowchart TD
    Start(("Start")) --> A["Log in to Campus Store Management System"]
    A --> B["Enter 'Store List' page"]
    B --> C["Browse basic store info (name, operating status)"]
    C --> D{"Click a store's details?"}
    D -- "Yes" --> E["View detailed info (distance, menu, hours)"]
    E --> F{"Any specific filter criteria?"}
    D -- "No" --> F
    F -- "Yes" --> G["Select filter criteria (type, status)"]
    G --> H{"Is filter format valid?"}
    H -- "No" --> I["Display error prompt & guide input correction"]
    H -- "Yes" --> J["System filters data"]
    J --> K{"Any matching stores?"}
    K -- "Yes" --> L["Display stores in list or map view"]
    K -- "No" --> M["Prompt: Unable to find matching stores"]
    M --> N["Suggest adjusting filter criteria"]
    L --> DB{"Is database connection normal?"}
    N --> DB
    I --> DB
    F -- "No" --> DB
    DB -- "No" --> Err["Prompt: Unable to query store data, try again later"]
    Err --> Done["Complete query process"]
    DB -- "Yes" --> Done
    Done --> End(("End"))
```

#### Use Case Diagram — Store Search

```mermaid
flowchart TD
    Actor["Campus User"] --> UC1(["Enter Store List Page"])
    UC1 -. "<<include>>" .-> UC2(["Browse Store List"])
    UC1 -. "<<include>>" .-> UC3(["Filter Store Criteria"])
    UC2 -. "<<include>>" .-> UC4(["View Store Detailed Info"])
    UC3 -. "<<include>>" .-> UC4
    UC5(["Prompt No Matching Stores"]) -. "<<extend>>" .-> UC3
    UC6(["Error Prompt & Correction Guidance"]) -. "<<extend>>" .-> UC3
```

---

## 7. Class Diagram

*(Store Operating Status Query System)*

```mermaid
classDiagram
    class QueryManager {
        +QueryCriteria criteria
        +queryStores() List~Store~
    }

    class QueryCriteria {
        +String type
        +StoreStatus status
        +Double distance
        +String location
    }

    class Store {
        +String name
        +String type
        +BusinessHours businessHours
        +StoreStatus status
        +String location
        +getOperatingStatus() StoreStatus
    }

    class BusinessHours {
        +Time openTime
        +Time closeTime
        +isOpen(currentTime: Time) Boolean
    }

    class StoreStatus {
        -String statusName
        +StoreStatus OPEN
        +StoreStatus CLOSED
    }

    QueryManager --> Store : returns matching
    QueryManager --> QueryCriteria : uses
    Store --> BusinessHours : has
    Store --> StoreStatus : has
```

* **`QueryManager`:** Receives the user's query criteria and returns a list of matching stores.
* **`QueryCriteria`:** Allows users to filter by specific attributes such as store type, operating status, distance, and location.
* **`Store`:** Stores detailed information (name, type, location, business hours) and retrieves current status via `getOperatingStatus()`.
* **`StoreStatus`:** Defines operating states such as `OPEN` ("Open") or `CLOSED` ("Closed").
* **`BusinessHours`:** Contains opening and closing times and uses `isOpen()` to determine whether the current time falls within business hours.

---

## 8. Sequence Diagrams

### 8.1 UI Sequence Diagram (Store Query Workflow)

```mermaid
sequenceDiagram
    actor User
    participant Home as System Homepage
    participant UI as Query Interface
    participant Ctrl as Query Controller
    participant Mgr as Store Manager

    User->>Home: Open System Homepage
    Home-->>User: Display homepage menu
    User->>Home: Click "Store Query" option
    Home->>UI: Navigate to Store Query Interface
    UI-->>User: Display filter input fields (type, status, location, distance)
    User->>UI: Enter query criteria
    User->>UI: Click "Search" button
    UI->>Ctrl: Forward query criteria
    Ctrl->>Mgr: Query matching stores
    Mgr-->>Ctrl: Return store list
    Ctrl-->>UI: Forward query results
    UI-->>User: Display query result list
    User->>UI: Click store item to view details
    UI->>Ctrl: Request store detailed info
    Ctrl->>Mgr: Retrieve store detailed info
    Mgr-->>Ctrl: Return detailed info
    Ctrl-->>UI: Forward detailed info
    UI-->>User: Display store detailed info
```

#### Complete Process Flow
1. From the system homepage, the user selects "Store Query" to enter the Query Interface.
2. The user enters filter criteria (store type, status, distance, location) and clicks the "Search" button.
3. The system forwards the criteria to the `Query Controller`, which passes them to the `Store Manager` for filtering.
4. Once the `Store Manager` returns the matching store list, the results are displayed on the Query Interface, allowing the user to select any store to view detailed information.

> **Note:** The `Query Controller` is included in this diagram to show a complete flow of how data sent from the UI is handled.

---

### 8.2 Application Core (AC) Sequence Diagram (Store Filtering Logic)

```mermaid
sequenceDiagram
    actor User
    participant Ctrl as Query Controller
    participant Mgr as Store Manager
    participant DB as Store Database
    participant Store as Store
    participant Hours as BusinessHours

    User->>Ctrl: Provide query criteria (type, status, distance, location)
    Ctrl->>Mgr: Forward query criteria
    Mgr->>DB: Query all stores
    DB-->>Mgr: Return full store list
    Mgr->>Store: Iterate through stores

    alt Check Store Type
        Store-->>Mgr: Type matches
    else Not Matching
        Store-->>Mgr: Exclude
    end

    alt Check Operating Status
        Store->>Hours: isOpen()
        Hours-->>Store: Return operating status
        Store-->>Mgr: Status matches
    else Not Matching
        Store-->>Mgr: Exclude
    end

    alt Check Distance & Location
        Store-->>Mgr: Calculate distance / check location
        Store-->>Mgr: Criteria match
    else Not Matching
        Store-->>Mgr: Exclude
    end

    Mgr-->>Ctrl: Return list of matching stores
    Ctrl-->>User: Display query results
```

#### Complete Process Flow
1. Based on the criteria provided by the user, the `Query Controller` requests the `Store Manager` to execute the query.
2. After retrieving all stores from the `Store Database`, the `Store Manager` sequentially filters by **type**, **operating status**, and **distance/location**.
3. **Type filtering** retains only stores matching the specified category.
4. **Operating status filtering** calls the store's `isOpen()` method (via `BusinessHours`) to verify whether it matches the user's selected status.
5. **Distance filtering** calculates the distance between each store and the target location to check if it falls within the selected range.
6. Once filtering is complete, the matching store list is returned and displayed to the user.
