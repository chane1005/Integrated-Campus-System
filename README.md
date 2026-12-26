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
* **Process Name:** Parking Space Management & Prediction Process
* **Rules & Workflow:**
  1. Receive real-time occupancy data from parking lot entrance/exit detection sensors and store/process it.
  2. Evaluate remaining spaces and display color-coded status indicators: **Red** (insufficient spaces $\rightarrow$ recommend nearby available lots) or **Green** (sufficient spaces $\rightarrow$ display estimated remaining count).
  3. Analyze accumulated historical parking data to forecast future availability across time slots.
* **Input / Source:** Motorcycle occupancy data / Parking lot detection system
* **Output / Destination:** Parking availability list / Parking Management System homepage

#### Data Dictionary (Parking UI Blueprint)
| ID | Name | Data Type (Length) | Key | Format / Rules / Range | Example |
| :--- | :--- | :--- | :---: | :--- | :--- |
| A | Parking Lot Name | `char(50)` | PK | Any character format | 中山大學管院停車場 |
| B | Available / Total Spaces | `int(5)/int(5)` | | `0~99999` / `0~99999` | `99/150` |
| C | Lot Description | `char(500)` | | Any character format | 機車150 |
| D | Status | `char(3)` | | Open (開放中) / Closed (關閉中) | 開放中 |

### 3.2 Campus Store Management System
* **Process Name:** Campus Store Operation Process
* **Rules & Workflow:**
  1. Receive new or updated store information (including operating hours) and update the system database.
  2. Vendors check in/out during operating hours to update status on the homepage: clicking an **Open** store displays its menu/products; clicking a **Closed** store recommends similar nearby stores.
  3. During special events (e.g., typhoons), vendors publish temporary announcements displayed on the Store Management homepage.
* **Input / Source:** Store operating data / Vendor portal
* **Output / Destination:** Store operating status / Store Management System homepage

#### Data Dictionary (Store UI Blueprint)
| ID | Name | Data Type (Length) | Key | Format / Rules / Range | Example |
| :--- | :--- | :--- | :---: | :--- | :--- |
| A | Store Name | `char(10)` | PK | Any character format | 武嶺福利社 |
| B | Business Type | `char(10)` | | Any character format | 商店 |
| C | Operating Status | `char(3)` | | Open (營業中) / Closed (已打烊) | 已打烊 |
| D | Services / Items | `char(20)` | | Any character format | 店內購物 |
| E | Business Hours | `char(15)` | | `Opening time:...` or `Closing time:...` | 開始營業時間: 07:00 |

---

## 4. Data Flow Diagrams (DFD) & Structure Chart

### 4.1 Level 0 & Level 1 DFD Process Grouping
The system is decomposed into **8 major functional processes**, interacting with external entities (Students, Campus Units, Teachers, Vendors, Users, Parking Detection System, Parking Data Admin) and corresponding data stores:

| Module | Input | Process | Output |
| :--- | :--- | :--- | :--- |
| **1.0 Student Leave Management** | Leave request data, Student basic data | Process student leave applications and approval records | Leave status returned to Leave Management System |
| **2.0 Course Selection Management** | Course selection data, Online course data, Student basic data | Process course enrollment and schedules | Results returned to Course Selection System |
| **3.0 Dormitory Application Management** | Dormitory application data, Student basic data | Process dormitory applications and assignments | Results returned to Dormitory Application System |
| **4.0 Online Course Info Management** | Online course data, Student basic data | Manage and serve online course materials/records | Results returned to Online Course System |
| **5.0 Campus Announcement Integration** | Campus announcement data | Aggregate, categorize, and publish departmental notices | Notices displayed on Announcement System |
| **6.0 Motorcycle Parking Management** | Parking occupancy data, Historical data | Real-time data collection, status light evaluation, and forecasting | Status & forecasts returned to Parking System |
| **7.0 Campus Store Management** | Store directory, Operating status, Temp notices, Products/Services | Manage store profiles, check-in status, notices, and product listings | Store info returned to Campus Store System |
| **8.0 Data & System Management** | Member list data, Push notification data, User basic data | Manage user accounts/permissions and push notifications | Results returned to Data Management System |

---

## 5. Entity-Relationship Diagram (ERD) & 3NF Schema
*(Example: Campus Motorcycle Parking Space Management System)*

### 5.1 Entities & Relationships
* **Entities:**
  * `User` (使用者)
  * `Parking Detection System` (停車場偵測系統)
  * `Parking Status Data` (車位狀態資料 — Weak Entity)
  * `Parking Data Admin` (停車場數據管理員)
* **Relationships:**
  * `User` (1) — *views* — (N) `Parking Status Data`
  * `Parking Detection System` (1) — *uploads* — (N) `Parking Status Data`
  * `Parking Data Admin` (1) — *manages* — (N) `Parking Status Data`

### 5.2 Relational Schema (3NF)
* `User` (**user_id**, user_name, account, password, email)
* `Parking_Detection_System` (**system_id**, parking_name)
* `Parking_Status_Data` (**system_id** [FK], **status_time**, remain_park)
* `Parking_Data_Admin` (**admin_id**, admin_name, account, password, email)

### 5.3 Relational Data Dictionary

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
| Parking Lot Name | `parking_name` | `Char` | 100 | — | 國研機車停車場 | S | |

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

*(Input legend: `U` = User input, `S` = System generated)*

---

## 6. Use Case Specifications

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

---

## 7. Class Diagram
*(Store Operating Status Query System)*

The design consists of **5 core classes**:

| Class | Attributes | Methods | Responsibility / Relationships |
| :--- | :--- | :--- | :--- |
| **`QueryManager`** (查詢管理) | `criteria: QueryCriteria` | `queryStores(): List<Store>` | Receives user query criteria, *uses* `QueryCriteria`, and *returns* matching `Store` objects. |
| **`QueryCriteria`** (查詢條件) | `type: String`<br>`status: StoreStatus`<br>`distance: Double`<br>`location: String` | — | Encapsulates user-specified filtering parameters. |
| **`Store`** (商店) | `name: String`<br>`type: String`<br>`businessHours: BusinessHours`<br>`status: StoreStatus`<br>`location: String` | `getOperatingStatus(): StoreStatus` | Stores detailed vendor info; *has* `BusinessHours` and `StoreStatus`. |
| **`StoreStatus`** (商店狀態) | `- statusName: String`<br>`open: StoreStatus`<br>`closed: StoreStatus` | — | Defines operating states (e.g., "Open" or "Closed"). |
| **`BusinessHours`** (營業時間) | `openTime: Time`<br>`closeTime: Time` | `isOpen(currentTime: Time): Boolean` | Stores opening/closing times and checks whether the store is currently open. |

---

## 8. Sequence Diagrams

### 8.1 UI Sequence Diagram (User Interaction Flow)
**Participants:** `User` $\rightarrow$ `SystemHomePage` $\rightarrow$ `QueryUI` $\rightarrow$ `QueryController` $\rightarrow$ `StoreManager`

1. User opens the `SystemHomePage` and selects **"Store Query"** to navigate to `QueryUI`.
2. `QueryUI` displays filter input fields (type, status, location, distance).
3. User enters filter criteria and clicks **"Query"**.
4. `QueryUI` forwards the criteria to `QueryController`, which requests matching stores from `StoreManager`.
5. `StoreManager` returns the filtered list back through `QueryController` to `QueryUI`, which displays the results.
6. User clicks a specific store item; `QueryUI` requests and displays its full details via `QueryController` and `StoreManager`.

### 8.2 Analysis Class (AC) Sequence Diagram (Filtering Logic)
**Participants:** `User` $\rightarrow$ `QueryController` $\rightarrow$ `StoreManager` $\rightarrow$ `StoreDatabase` $\rightarrow$ `Store` $\rightarrow$ `BusinessHours`

1. `User` submits query criteria (type, status, distance, location) to `QueryController`, which forwards them to `StoreManager`.
2. `StoreManager` retrieves all stores from `StoreDatabase` and iterates through each `Store`:
   * **Type Check (`alt`):** Keep if store type matches; otherwise exclude.
   * **Operating Status Check (`alt`):** Call `BusinessHours.isOpen()` to verify current status; keep if matched, otherwise exclude.
   * **Distance & Location Check (`alt`):** Calculate distance / check location; keep if within criteria, otherwise exclude.
3. `StoreManager` returns the final filtered list to `QueryController`, which displays the results to the `User`.
