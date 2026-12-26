# Integrated Campus System (整合式校園系統)

**System Analysis and Design — Group 8 Final Report**

### Team Members

* `B114020008` Hao-Lun Lin
* `B114020011` Yu-Cheng Chang
* `B114020019` Shih-Chuan Tung
* `B114020023` Ching-Tang Fang
* `B114020024` Chang-En Wu
* `B114020045` Tsung-Lin Wu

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
| ----- | ----- | ----- | ----- | ----- | ----- |
| User registers account | User data | User | Enter basic profile info | Registration page | User |
| User logs in | Credentials | User | Verify login credentials | Homepage | User |
| User logs out | Logout request | User | Terminate session | Homepage | User |
| User changes password | New password | User | Enter and update password | User profile page | User |
| User links school account | School account | User | Enter school account info | User profile page | System |
| Integrate legacy systems | Legacy system data | System | Import and integrate fragmented campus systems | Homepage | System |
| Integrate campus announcements | Announcement data | System | Fetch and consolidate departmental notices | Homepage | System |

### 2.2 Parking Space Management System

| Event | Trigger | Source | Activity | Response | Destination |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Collect parking data | Parking data | System | Gather occupancy data from each parking lot | Upload to system database | System |
| Refresh data periodically | Parking data | System | Periodically refresh and display latest status | Parking system homepage | User |
| Recommend nearby lots | Low-space alert | System | Recommend nearby lots with available spaces | Recommended lot list | User |
| Visualize occupancy data | Remaining space count | System | Convert remaining count into status indicator lights | Status indicator lights | User |
| Forecast parking availability | Historical parking data | System | Predict available spaces per time slot | Parking forecast list | User |
| Search parking lots | Parking lot criteria | User | Query parking lots matching criteria | Matching parking lots | User |

### 2.3 Campus Store Management System

| Event | Trigger | Source | Activity | Response | Destination |
| ----- | ----- | ----- | ----- | ----- | ----- |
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

* **Process Name:** Parking Space Management & Prediction Process
* **Input / Source:** Motorcycle occupancy data / Parking lot detection system
* **Output / Destination:** Parking availability list / Parking Management System homepage

#### Data Dictionary (Parking UI Blueprint)

| ID | Name | Data Type (Length) | Key | Format / Rules / Range | Example |
| ----- | ----- | ----- | ----- | ----- | ----- |
| A | Parking Lot Name | `char(50)` | PK | Any character format | NSYSU College of Management Parking Lot |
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

* **Process Name:** Campus Store Operation Process
* **Input / Source:** Store operating data / Vendor portal
* **Output / Destination:** Store operating status / Store Management System homepage

#### Data Dictionary (Store UI Blueprint)

| ID | Name | Data Type (Length) | Key | Format / Rules / Range | Example |
| ----- | ----- | ----- | ----- | ----- | ----- |
| A | Store Name | `char(10)` | PK | Any character format | Wuling Campus Store |
| B | Business Type | `char(10)` | | Any character format | Retail Store |
| C | Operating Status | `char(3)` | | Open / Closed | Closed |
| D | Services / Items | `char(20)` | | Any character format | In-store Shopping |
| E | Business Hours | `char(15)` | | `Opening time:...` or `Closing time:...` | Opening time: 07:00 |

---

## 4. Data Flow Diagrams (DFD) & Structure Chart

### 4.1 Level 1 DFD Process Grouping

The system is decomposed into **8 major functional processes**, interacting with external entities and corresponding data stores:

| Module | Input | Process | Output |
| ----- | ----- | ----- | ----- |
| **1.0 Student Leave Management** | Leave request data, Student basic data | Process student leave applications and approval records | Leave status returned to Leave Management System |
| **2.0 Course Selection Management** | Course selection data, Online course data, Student basic data | Process course enrollment and schedules | Results returned to Course Selection System |
| **3.0 Dormitory Application Management** | Dormitory application data, Student basic data | Process dormitory applications and assignments | Results returned to Dormitory Application System |
| **4.0 Online Course Info Management** | Online course data, Student basic data | Manage and serve online course materials/records | Results returned to Online Course System |
| **5.0 Campus Announcement Integration** | Campus announcement data | Aggregate, categorize, and publish departmental notices | Notices displayed on Announcement System |
| **6.0 Motorcycle Parking Management** | Parking occupancy data, Historical data | Real-time data collection, status light evaluation, and forecasting | Status & forecasts returned to Parking System |
| **7.0 Campus Store Management** | Store directory, Operating status, Temp notices, Products/Services | Manage store profiles, check-in status, notices, and product listings | Store info returned to Campus Store System |
| **8.0 Data & System Management** | Member list data, Push notification data, User basic data | Manage user accounts/permissions and push notifications | Results returned to Data Management System |

#### 1.0 Student Leave Application Processing

```mermaid
flowchart LR
    S["Student"] <--> P1("1.0 Leave Processing")
    CU["Campus Unit"] <--> P1
    T["Teacher"] <--> P1
    DS1[("Student Basic Data")] --> P1
    P1 <--> DS2[("Leave Related Data")]
```

#### 2.0 Student Course Selection Processing

```mermaid
flowchart LR
    S["Student"] <--> P2("2.0 Course Selection Processing")
    CU["Campus Unit"] <--> P2
    T["Teacher"] <--> P2
    P2 <--> DS1[("Course Selection Data")]
    DS2[("Online Course Data")] --> P2
    DS3[("Student Basic Data")] --> P2
```

#### 3.0 Dormitory Application Processing

```mermaid
flowchart LR
    S["Student"] <--> P3("3.0 Dormitory Application Processing")
    CU["Campus Unit"] <--> P3
    P3 <--> DS1[("Dormitory Related Data")]
    DS2[("Student Basic Data")] --> P3
```

#### 4.0 Online Course Information Processing

```mermaid
flowchart LR
    S["Student"] <--> P4("4.0 Online Course Processing")
    CU["Campus Unit"] <--> P4
    T["Teacher"] <--> P4
    P4 <--> DS1[("Online Course Related Data")]
    DS2[("Student Basic Data")] --> P4
```

#### 5.0 Campus Announcement Processing

```mermaid
flowchart LR
    CU["Campus Unit"] <--> P5("5.0 Campus Announcement Processing")
    P5 --> U["User"]
    P5 <--> DS1[("Campus Announcement Data")]
```

#### 6.0 Campus Motorcycle Parking Space Management

```mermaid
flowchart LR
    PDS["Parking Detection System"] --> P6("6.0 Campus Motorcycle Parking Space Management")
    PDA["Parking Data Admin"] <--> P6
    P6 <--> DS1[("Parking Status Data")]
    DS2[("Historical Parking Data")] --> P6
    P6 <--> DS3[("Prediction Result Data")]
```

#### 7.0 Campus Store Management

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

```mermaid
flowchart LR
    DS1[("Member List Data")] <--> P8("8.0 Data & System Management")
    DS2[("Push Notification Data")] <--> P8
    P8 <--> DS3[("User Basic Data")]
```

### 4.2 Level 0 DFD

```mermaid
flowchart TB
    U["User"]

    U <--> P1("1.0 Leave Processing")
    U <--> P2("2.0 Course Selection")
    U <--> P3("3.0 Dormitory Application")
    U <--> P4("4.0 Online Course Processing")
    P5("5.0 Campus Announcements") --> U
    P6("6.0 Motorcycle Parking Mgmt") --> U
    P7("7.0 Campus Store Mgmt") --> U
    U <--> P8("8.0 Data & System Mgmt")

    CU["Campus Unit"] <--> P1 & P2 & P3 & P4 & P5
    T["Teacher"] <--> P1 & P2 & P4
    PDS["Parking Detection System"] --> P6
    PDA["Parking Data Admin"] <--> P6
    ST["Store / Vendor"] <--> P7
```

### 4.3 Structure Chart (Block Diagram)

```mermaid
flowchart TD
    Root["Integrated Campus System"]
    Root --> M1["1.0 Leave Processing"]
    Root --> M2["2.0 Course Selection Processing"]
    Root --> M3["3.0 Dormitory Application Processing"]
    Root --> M4["4.0 Online Course Processing"]
    Root --> M5["5.0 Campus Announcement Processing"]
    Root --> M6["6.0 Campus Motorcycle Parking Management"]
    Root --> M7["7.0 Campus Store Management"]
    Root --> M8["8.0 Data & System Management"]
```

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

### 5.2 Relational Schema (3NF)

* `User` (**user_id**, user_name, account, password, email)
* `Parking_Detection_System` (**system_id**, parking_name)
* `Parking_Status_Data` (**system_id** [FK $\rightarrow$ `Parking_Detection_System.system_id`], **status_time**, remain_park)
* `Parking_Data_Admin` (**admin_id**, admin_name, account, password, email)

### 5.3 Relational Data Dictionary

#### `User`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| User ID | `user_id` | `Char` | 10 | 1 letter + 9 digits | `B000000001` | S | PK |
| User Name | `user_name` | `Char` | 50 | — | Xiao-Ming Wang | U | |
| Account | `account` | `Char` | 30 | — | `wangxiaoming123` | U | |
| Password | `password` | `Char` | 100 | — | `mypassword` | U | |
| Email | `email` | `Char` | 100 | — | `example@mail.com` | U | |

#### `Parking_Detection_System`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Parking Lot ID | `system_id` | `Char` | 5 | — | `016` | S | PK |
| Parking Lot Name | `parking_name` | `Char` | 100 | — | International Research Building Motorcycle Lot | S | |

#### `Parking_Status_Data`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Parking Lot ID | `system_id` | `Char` | 5 | — | `016` | S | PK, FK $\rightarrow$ `Parking_Detection_System(system_id)` |
| Status Timestamp | `status_time` | `DATETIME` | — | `YYYY-MM-DD HH:MM:SS` | `2024-12-08 14:30:00` | S | PK |
| Est. Remaining Spaces | `remain_park` | `Int` | 5 | $\ge 0$ | `25` | S | |

#### `Parking_Data_Admin`

| Element | Column Name | Type | Length | Format / Constraints | Example | Input | Key |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Admin ID | `admin_id` | `Char` | 10 | 1 letter + 9 digits | `P000000001` | S | PK |
| Admin Name | `admin_name` | `Char` | 50 | — | Xiao-Hua Li | U | |
| Account | `account` | `Char` | 30 | — | `admin_account` | U | |
| Password | `password` | `Char` | 100 | — | `admin_password` | U | |
| Email | `email` | `Char` | 100 | — | `admin@mail.com` | U | |

*(Input legend: `U` = User input, `S` = System generated)*

---

## 6. Use Case Specifications, Activity Diagrams & Use Case Diagrams

### 6.1 View Parking Lot Availability Status

* **Actor:** Campus Users (students, faculty, staff)
* **Goal:** Quickly check real-time availability across campus parking lots.
* **Precondition:** Valid and accurate parking occupancy data exists in the system.
* **Postcondition:** User views parking lot status details, or receives a "No matching parking lots found" notice.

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

### 6.2 Query Store Operating Status

* **Actor:** Campus Users (students, faculty, staff)
* **Goal:** Quickly search for campus stores matching specific criteria (operating status, distance, services).
* **Precondition:** Valid and accurate store data exists in the system.
* **Postcondition:** User views the filtered store list/details, or receives a "No matching stores found" notice.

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