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

![Parking Space Management Flowchart](images/Parking_Flowchart.png)

* **Flowchart Translation:**
  * Input: `Parking Lot Occupancy Data` splits into two branches:
    1. **Prediction Branch:** `Accumulated Parking Lot Occupancy Data` $\rightarrow$ `Parking Space Prediction` $\rightarrow$ `Parking Space Prediction Results`.
    2. **Real-Time Status Branch:** `Data Processing` $\rightarrow$ **Decision:** *Are parking spaces sufficient?*
       * **No (N):** Display red light and show recommended parking lot list.
       * **Yes (Y):** Display green light and show estimated remaining spaces.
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

![Campus Store Management Flowchart](images/Store_Flowchart.png)

* **Flowchart Translation:**
  * Input: `Store / Vendor` splits into three branches:
    1. `Data Upload / Update` $\rightarrow$ `Operating Stores List`.
    2. `Operating Status Update` $\rightarrow$ **Decision:** *Currently open?*
       * **No (N):** `Other Stores List` (recommend similar nearby stores).
       * **Yes (Y):** `Store Product & Menu List`.
    3. `Special Event Announcement` $\rightarrow$ `Announcements`.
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

![DFD 1.0 Student Leave Application](images/Leave_Application.png)

* **External Entities:** Student (bidirectional), Campus Unit (bidirectional), Teacher (bidirectional)
* **Process:** `1.0 Leave Processing`
* **Data Stores:** Student Basic Data (read-only input), Leave Related Data (bidirectional)

#### 2.0 Student Course Selection Processing

![DFD 2.0 Student Course Selection](images/Student_Courses_Management.png)

* **External Entities:** Student (bidirectional), Campus Unit (bidirectional), Teacher (bidirectional)
* **Process:** `2.0 Course Selection Processing`
* **Data Stores:** Course Selection Data (bidirectional), Online Course Data (read-only input), Student Basic Data (read-only input)

#### 3.0 Dormitory Application Processing

![DFD 3.0 Dormitory Application](images/Dorm_Application.png)

* **External Entities:** Student (bidirectional), Campus Unit (bidirectional)
* **Process:** `3.0 Dormitory Application Processing`
* **Data Stores:** Dormitory Related Data (bidirectional), Student Basic Data (read-only input)

#### 4.0 Online Course Information Processing

![DFD 4.0 Online Courses Management](images/Online_Courses_Management.png)

* **External Entities:** Student (bidirectional), Campus Unit (bidirectional), Teacher (bidirectional)
* **Process:** `4.0 Online Course Processing`
* **Data Stores:** Online Course Related Data (bidirectional), Student Basic Data (read-only input)

#### 5.0 Campus Announcement Processing

![DFD 5.0 Campus Announcement Management](images/Announcement_Management.png)

* **External Entities:** Campus Unit (bidirectional), User (output only)
* **Process:** `5.0 Campus Announcement Processing`
* **Data Stores:** Campus Announcement Related Data (bidirectional)

#### 6.0 Campus Motorcycle Parking Space Management

![DFD 6.0 Campus Parking Management](images/Campus_Parking_Management.png)

* **External Entities:** Parking Detection System (input only), Parking Data Admin (bidirectional)
* **Process:** `6.0 Campus Motorcycle Parking Space Management`
* **Data Stores:** Parking Status Data (bidirectional), Historical Parking Data (read-only input), Prediction Result Data (bidirectional)

#### 7.0 Campus Store Management

![DFD 7.0 Campus Store Management](images/Campus_Store_Management.png)

* **External Entities:** Store / Vendor (bidirectional)
* **Process:** `7.0 Campus Store Management`
* **Data Stores:** Store List Data (bidirectional), Operating Status Data (bidirectional), Store Basic Data (bidirectional), Services & Products Data (bidirectional), Temporary Announcement Data (bidirectional)

#### 8.0 Data & System Management

![DFD 8.0 Data and System Management](images/Data_and_System%20Management.png)

* **Process:** `8.0 Data & System Management`
* **Data Stores:** Member List Data (bidirectional), Push Notification Data (bidirectional), User Basic Data (bidirectional)

### 4.2 Level 0 DFD

![Level 0 DFD](images/Level_0_DFD.png)

* **Overview:** Consolidates all 8 processes (`1.0` through `8.0`) around the central `User` entity, showing how campus administrative units, teachers, vendors, parking detection systems, and administrators exchange data with their respective data stores.

### 4.3 Structure Chart (Block Diagram)

![Structure Chart / Block Diagram](images/block_diagram.png)

* **Root Module:** `Integrated Campus System`
* **Sub-modules & Data/Control Flows:**
  * `1.0 Leave Processing` $\leftrightarrow$ Leave Related Data (input), Process Completed (output)
  * `2.0 Course Selection Processing` $\leftrightarrow$ Course Selection Data (input), Process Completed (output)
  * `3.0 Dormitory Application Processing` $\leftrightarrow$ Dormitory Related Data (input), Process Completed (output)
  * `4.0 Online Course Processing` $\leftrightarrow$ Online Course Data (input), Process Completed (output)
  * `5.0 Campus Announcement Processing` $\leftrightarrow$ Campus Announcement Data (input), Process Completed (output)
  * `6.0 Campus Motorcycle Parking Management` $\leftrightarrow$ Parking Space Data (input), Process Completed (output)
  * `7.0 Campus Store Management` $\leftrightarrow$ Campus Store Data (input), Process Completed (output)
  * `8.0 Data & System Management` $\leftrightarrow$ Push Notification Data & Member List Data (input), Process Completed (output)

---

## 5. Entity-Relationship Diagram (ERD) & 3NF Schema

*(Example: Campus Motorcycle Parking Space Management System)*

### 5.1 ERD

![Entity-Relationship Diagram](images/ERD.png)

* **Entities:**
  * `User` (`user_id` [PK], `user_name`, `account`, `password`, `email`)
  * `Parking Detection System` (`system_id` [PK], `parking_name`)
  * `Parking Status Data` *(Weak Entity)* (`status_time` [partial key], `remain_park`)
  * `Parking Data Admin` (`admin_id` [PK], `admin_name`, `account`, `password`, `email`)
* **Relationships:**
  * `User` (1) — *views* — (N) `Parking Status Data`
  * `Parking Detection System` (1) — *uploads* (identifying relationship) — (N) `Parking Status Data`
  * `Parking Data Admin` (1) — *manages* — (N) `Parking Status Data`

### 5.2 Relational Schema (3NF)

![Relational Schema 3NF](images/Junction_Table.png)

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
* **Main Flow:**
  1. User logs into the Campus Motorcycle Parking Management System.
  2. System displays basic info for all parking lots (name, total spaces, remaining spaces).
  3. User optionally applies filter criteria (e.g., location, remaining spaces).
  4. System displays the filtered list; user can click a lot to view its map and space distribution.
* **Exception Flows:**
  1. *No matching results:* System displays "No matching parking lots found" and suggests adjusting filters (`<<extend>>`).
  2. *Invalid filter input:* System displays an error message and guides the user to correct it (`<<extend>>`).

#### Activity Diagram — Parking Search

![Activity Diagram for Parking Search](images/Activity_Diagram_for_a_Use_Case_of_Parking_Search.png)

* **Flow Translation:**
  1. Start $\rightarrow$ Campus user enters Campus Motorcycle Parking Management System $\rightarrow$ System displays basic info of all parking lots.
  2. **Decision:** *Does the user select filter criteria?*
     * **No:** User directly browses basic info of all parking lots.
     * **Yes:** User selects filter criteria (e.g., lot location, remaining spaces) $\rightarrow$ System displays filtered parking lot list.
       * **Decision:** *Are there matching parking lots?*
         * **Yes:** User clicks to view lot details $\rightarrow$ Display parking lot map and remaining space distribution.
         * **No:** System prompts "No matching parking lots" $\rightarrow$ Suggest user adjust filter criteria.
  3. **Decision:** *Did an error occur in filter criteria or operation?*
     * **Yes:** System provides an error prompt and guides the user to correct it.
  4. End.

#### Use Case Diagram — Parking Search

![Use Case Diagram for Parking Search](images/Use_Case_Diagram_of_Parking_Search.png)

* **Diagram Translation:**
  * **Actor:** `Campus User` $\rightarrow$ `Enter Parking Status List Page`
  * `<<include>>`: `Filter Parking Lots`, `Browse Parking Lot Info`
  * Both `Filter Parking Lots` and `Browse Parking Lot Info` `<<include>>` `View Detailed Info`.
  * `No Results Prompt` and `Error Prompt` `<<extend>>` `Filter Parking Lots`.

### 6.2 Query Store Operating Status

* **Actor:** Campus Users (students, faculty, staff)
* **Goal:** Quickly search for campus stores matching specific criteria (operating status, distance, services).
* **Precondition:** Valid and accurate store data exists in the system.
* **Postcondition:** User views the filtered store list/details, or receives a "No matching stores found" notice.
* **Main Flow:**
  1. User logs into the Campus Store Management System and opens the "Store List" page.
  2. User browses basic store info (name, operating status) or clicks a store for full details (distance, menu, hours).
  3. Optionally, user applies filters (store type, operating status, distance, location).
  4. System validates criteria, queries the database, and displays matching stores in list or map view.
* **Exception Flows:**
  1. *No matching stores:* System displays "Unable to find matching stores" and suggests adjusting criteria (`<<extend>>`).
  2. *Invalid filter format (e.g., non-numeric distance):* System displays an error prompt and guides correction (`<<extend>>`).
  3. *Database connection failure:* System displays "Unable to query store data right now, please try again later."

#### Activity Diagram — Store Search

![Activity Diagram for Store Search](images/Activity_Diagram_for_a_Use_Case_of_Store_Search.png)

* **Flow Translation:**
  1. Start $\rightarrow$ Log in to Campus Store Management System $\rightarrow$ Enter "Store List" page $\rightarrow$ Browse basic store info (name, operating status).
  2. **Decision:** *Click a store's details?* $\rightarrow$ **Yes:** View detailed info (distance, menu, business hours).
  3. **Decision:** *Any specific filter criteria?*
     * **Yes:** Select filter criteria (store type, operating status) $\rightarrow$ **Decision:** *Is filter format valid?*
       * **No:** Display error prompt and guide input correction.
       * **Yes:** System filters data $\rightarrow$ **Decision:** *Any matching stores?*
         * **Yes:** Display store info in list or map view.
         * **No:** Prompt "Unable to find matching stores" $\rightarrow$ Suggest adjusting filter criteria.
  4. **Decision:** *Is system-to-database connection normal?*
     * **No:** Prompt "Unable to query store data right now, please try again later."
  5. Complete query process $\rightarrow$ End.

#### Use Case Diagram — Store Search

![Use Case Diagram for Store Search](images/Use_Case_Diagram_of_Store_Search.png)

* **Diagram Translation:**
  * **Actor:** `Campus User` $\rightarrow$ `Enter Store List Page`
  * `<<include>>`: `Browse Store List`, `Filter Store Criteria`
  * Both `Browse Store List` and `Filter Store Criteria` `<<include>>` `View Store Detailed Info`.
  * `Prompt No Matching Stores` and `Error Prompt & Correction Guidance` `<<extend>>` `Filter Store Criteria`.

---

## 7. Class Diagram

*(Store Operating Status Query System)*

![Class Diagram of Store Search](images/Class_Diagram_of_Store_Search.png)

The system design consists of **5 core classes**:

| Class | Attributes | Methods | Relationships |
| ----- | ----- | ----- | ----- |
| **`QueryManager`** (查詢管理) | `criteria: QueryCriteria` | `queryStores(): List<Store>` | Uses `QueryCriteria`; returns matching `Store` objects |
| **`QueryCriteria`** (查詢條件) | `type: String`, `status: StoreStatus`, `distance: Double`, `location: String` | — | Used by `QueryManager` to filter results |
| **`Store`** (商店) | `name: String`, `type: String`, `businessHours: BusinessHours`, `status: StoreStatus`, `location: String` | `getOperatingStatus(): StoreStatus` | Has `BusinessHours` and `StoreStatus` |
| **`BusinessHours`** (營業時間) | `openTime: Time`, `closeTime: Time` | `isOpen(currentTime: Time): Boolean` | Belongs to `Store`; evaluates whether the store is currently open |
| **`StoreStatus`** (商店狀態) | `statusName: String`, `OPEN: StoreStatus`, `CLOSED: StoreStatus` | — | Defines operating states (Open / Closed) |

---

## 8. Sequence Diagrams

### 8.1 UI Sequence Diagram (Store Query Workflow)

![UI Sequence Diagram of Store Search](images/User_Interface_Sequence%20Diagram_of_Store_Search.png)

* **Participants:** `User`, `System Homepage`, `Query Interface`, `Query Controller`, `Store Manager`
* **Workflow Translation:**
  1. `User` opens `System Homepage` $\rightarrow$ `System Homepage` displays main menu.
  2. `User` clicks "Store Query" option $\rightarrow$ navigates to `Query Interface`, which displays filter input fields (type, status, location, distance).
  3. `User` enters query criteria and clicks "Search" button.
  4. `Query Interface` forwards query criteria to `Query Controller`, which queries matching stores from `Store Manager`.
  5. `Store Manager` returns the store list $\rightarrow$ `Query Controller` forwards query results $\rightarrow$ `Query Interface` displays the query result list to `User`.
  6. `User` clicks a store item to view details $\rightarrow$ `Query Interface` requests store details via `Query Controller` $\rightarrow$ `Store Manager` retrieves and returns detailed info $\rightarrow$ `Query Interface` displays store detailed info to `User`.

### 8.2 Application Core (AC) Sequence Diagram (Store Filtering Logic)

![Application Core Sequence Diagram of Store Search](images/Application_Core_Sequence_Diagram_of_Store_Search.png)

* **Participants:** `User`, `Query Controller`, `Store Manager`, `Store Database`, `Store`, `BusinessHours`
* **Workflow Translation:**
  1. `User` provides query criteria (type, status, distance, location) to `Query Controller` $\rightarrow$ forwarded to `Store Manager`.
  2. `Store Manager` queries all stores from `Store Database` and receives the full store list, then iterates through each `Store`:
     * **`alt [Check Store Type]`:** If type matches, keep; `[Not Matching]` $\rightarrow$ exclude.
     * **`alt [Check Operating Status]`:** `Store` calls `isOpen()` on `BusinessHours` $\rightarrow$ returns operating status. If status matches, keep; `[Not Matching]` $\rightarrow$ exclude.
     * **`alt [Check Distance & Location]`:** Calculate distance / check location. If criteria match, keep; `[Not Matching]` $\rightarrow$ exclude.
  3. `Store Manager` returns the filtered list of matching stores to `Query Controller` $\rightarrow$ `Query Controller` displays query results to `User`.