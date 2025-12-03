# AeroNetB Aerospace Digital Production Database Design Specification

# I. Title Page

Student Name: [Please Fill in Name]

Student ID: [Please Fill in ID]

Course Name: [Please Fill in Course Name]

Submission Date: [Please Fill in Submission Date]

# II. Project Background and Objectiv/es

## 2.1 Business Development Drivers

As a core supplier of key components in the global aerospace industry, AeroNetB Aerospace has undertaken high-end orders in recent years, such as the Airbus A350 fuselage reinforcement frame and the Boeing 787 wing spoiler. Its business scale has achieved an average annual growth of 22%. With the transformation of aerospace manufacturing towards "customization, lightweight, and intelligence", the company's existing management model based on traditional ERP and paper-based records can no longer meet the production needs.

## 2.2 Core Pain Point Analysis

1. **Production** **Collaboration** **Disruption**: Data on workshop equipment operation, material inventory status, and process progress are scattered across different systems. Production scheduling requires manual verification of multi-source data, leading to fluctuations in order delivery cycles.

2. **Inefficient** **Quality** **Traceability**: The entire chain of data from raw material batches to finished product inspection is fragmented.

3. **Inaccurate** **Cost Control**: Statistics on cost data such as equipment energy consumption and material waste are lagging, failing to provide real-time support for process optimization, resulting in fluctuations in the manufacturing cost per unit product.

**4.** **Prominent** **Compliance** **Risks**: Audits by FAA and EASA require the retention of a complete production data chain. Under the existing model, the workload of data supplementary recording and verification is heavy, posing the risk of compliance penalties.

## 2.3 Database Design Objectives

To build an intelligent database system supporting the entire "production - quality/-cost-compliance" chain. Specific objectives include: realizing real-time collection and sharing of production data, improving process collaboration efficiency by 40%; establishing a full-life-cycle quality traceability mechanism, reducing problem localization time to within 2 hours; constructing a dynamic cost accounting model, improving manufacturing cost control accuracy to ±3%; meeting the highest compliance standards in the aerospace industry, achieving a 100% audit pass rate.

# III. Requirement Analysis and Specifications

**3.1 Business Requirement Matrix**

<table border="1" ><tr>
<td>Business Domain</td>
<td>Core Requirements</td>
<td>Priority</td>
<td>Data<br>Characteristics</td>
</tr><tr>
<td>Production<br>Execution</td>
<td>Real-time update of<br>process progress,<br>equipment task<br>scheduling, production<br>abnormality early warning</td>
<td>PO (Highest)</td>
<td>High-frequency<br>real-time data,<br>mainly structured</td>
</tr><tr>
<td>Quality Control</td>
<td>Multi-dimensional<br>inspection data recording, defective product tracking, quality report generation</td>
<td>PO</td>
<td>Structured + semi-<br>structured,<br>requiring long-term archiving</td>
</tr><tr>
<td>Material<br>Management</td>
<td>Real-time inventory<br>monitoring, material<br>demand calculation,<br>supplier collaboration</td>
<td>P1</td>
<td>Structured, with<br>strong transactional nature</td>
</tr><tr>
<td>Cost Accounting</td>
<td>Real-time collection of<br>energy<br>consumption/material/laborcosts, cost deviation<br>analysis</td>
<td>P1</td>
<td>Mixed structure,<br>requiring<br>association with<br>multi-source data</td>
</tr><tr>
<td>Compliance<br>Management</td>
<td>Data audit tracking,<br>automatic generation of<br>compliance reports</td>
<td>PO</td>
<td>Mainly operation<br>logs, non-<br>tamperable</td>
</tr></table>

## 3.2 Non-Functional Requirement Specifications

**1.** **Performance** **Specifications**: Production data writing delay ≤ 100ms, concurrent query supporting simultaneous operation by more than 100 users, response time for historical quality data query ≤ 300ms, equipment data collection throughput ≥ 2000records/second.

**2.** **Security** **Specifications**: Sensitive data (such as process parameters, customer orders) shall be stored with national secret SM4 encryption. Data access shall follow the "minimum privilege" principle. Operation logs shall be retained for ≥5years, meeting the aerospace industry data security standards.

3. **Reliability** **Specifications**: Database system availability ≥ 99.95%. Data backup shall adopt the strategy of "second-level incremental backup + daily full backup + off-site disaster recovery". Fault recovery time ≤ 30 minutes.

4. **Scalability** **Specifications**: Supporting data expansion for new types of aerospace components (such as engine blades) and being compatible with data access requirements of newly added Al quality inspection systems in the future.

# IV. Conceptual Data Model

## 4.1 Core Entity Definition

Based on business requirements, key entities extracted include: Work Order (WorkOrder), Process (Process), Aerospace Component (AeroComponent), Inspection Item (Inspectionltem), Production Equipment (ProductionEquipment), Material Batch (MaterialBatch), Cost Record (CostRecord), etc.

## 4.2 Key Entity Attributes

1. **Work** **Order** **(WorkOrder)**: Work Order ID (PK), Order Number (FK), Component ID (FK),Production Quantity, Planned Start Time, Planned Completion Time, Actual Start Time, Actual Completion Time, Production Status (To Be Produced/In Production/Completed/Suspended), Leader ID (FK), Quality Inspection Status, Cost Collection ID (FK), Creation Time, Update Time.

**2.** **Process** **(Process)**: Process ID (PK), Work Order ID (FK), Process Name, Process Type (Machining/Assembly/Inspection), Equipment ID (FK), Process Parameter JSON,Planned Duration, Actual Duration, Start Time, End Time, Process Status, Operator ID (FK), Quality Result ID (FK).

3. **Inspection** **Item** **(Inspectionltem)**: Inspection ID (PK), Process ID (FK), Inspection Type (Dimension/Mechanical Performance/Surface Quality), Inspection Standard Value, Inspection ActuaI Value, Inspection Error, Inspection Equipment ID (FK), Inspection Time, Inspector ID (FK), Non-Conformance Reason (nullable), Handling Measure (nullable).

4.

**Production Equipment (ProductionEquipment):** Equipment ID (PK), Equipment Name, Equipment Model, Equipment Type (CNC Machine Tool/Five-Axis Machining Center/Inspection Instrument), Affiliated Workshop ID (FK), Equipment Status

(Running/Standby/Faulty/Maintenance), Rated Capacity, Real-time Energy Consumption, Last Maintenance Time, Next Maintenance Reminder Time, Calibration Cycle, Calibration Status.

## 4.3 Entity Relationship Model

An ER diagram is used to clearly present the relationships between entities. The core relationships are as follows:

5. **Work** **Order and** **Process**: One-to-many (1:N). One work order includes multiple processes, and each process belongs to a unique work order, associated through "Work Order ID".

6. **Process** **and** **Inspection** **Item**: One-to-many (1:N). One process corresponds to multiple inspection items, and each inspection item is bound to a unique process.

7. **Production** **Equipment and** **Process**: One-to-many (1:N). One piece of equipment can execute multiple processes, and one process is assigned to one piece of equipment, associated through "Equipment ID".

**8.** **Material** **Batch** **and** **Work** **Order**: Many-to-many (M:N). One material batch can be used for multiple work orders, and one work order requires multiple types of materials. The usage amount and consumption time are recorded through the "Material-Work Order Association Table".

**9.** **Process** **and** **Employee**: Many-to-many (M:N). One process requires collaboration among multiple employees, and one employee can participate in multiple processes. The division of labor and working hours are recorded through the "Process-Employee Association Table".

<!-- **4.4 ER Diagram** -->

<!-- - - e -- CN - Oe lo - - - 1 - -- MCTHE mT B% m Ranga M -- - -- DT - O - Te - - 1 - Pe W Wa0 VC - - VAC -- W - - W -- 1 - Latren la 2 - P V - - PC Enstm W - Ea M AT H% N 0 y RCpy ST -- AT - MP - Rd e g e P Rge No I La rranc e M - - - La He W Get e - N 1 Ca C - Ct C W C S MT - ST - - - - -- P - - P M N - - - - - - - - - - - - - 1 C T -- KO - - T - Se 1 - P - - A P - - da A D p P - BT Sat Te MT - Deae - - CngP T -- D T - - Sg - - Aet M P P - See - A T - O - -- - - - - - - 0 - - - I N - -- - M C Aa - - P - - - - - It - -- Ing - -- -- Inpote B - 10 - - C -->

# V. Logical Data Model Design

## 5.1 Database Architecture Selection

A hybrid architecture of "main database + dedicated database" is adopted to adapt to multi-type data requirements. The architecture is as follows:

1. **Main** **Database:** **PostgreSQL**: Stores core structured business data, including production work orders, processes, materials, costs, etc. Its advantages lie in supporting complex transaction processing, JSON data types (adapting to semi-structured process parameters), and powerful indexing functions, meeting the high-precision data management needs of aerospace manufacturing.

**2.** **Time-Series** **Database: TimescaleDB**: As a PostgreSQL plug-in, it is specially used to store real-time equipment data (such as energy consumption, operating parameters) and inspection time-series data. It optimizes the storage and query of time-series data and supports aggregate analysis by time window, providing support for production monitoring.

**3.** **Document Database:** **Elasticsearch**: Stores associated information of unstructured data, such as inspection report PDF metadata, process drawing attributes, operation logs,etc. It supports full-text search and improves the efficiency of compliance audits.

## 5.2 Core Table Structure Design (PostgreSQL)

**5.2.1 Work Order Table (workorder)**

<table border="1" ><tr>
<td>Column<br>Name</td>
<td>Data Type</td>
<td>Constraints</td>
<td>Default Value</td>
<td>Descriptio n</td>
</tr><tr>
<td>workorderi d</td>
<td>VARCHA<br>R(20)</td>
<td>PK, NOT NULL, UNIQUE</td>
<td>-</td>
<td>Work<br>order<br>number,<br>format<br>"WO-<br>YYYYMM DD-XXX"</td>
</tr><tr>
<td>orderno</td>
<td>VARCHA<br>R(20)</td>
<td>FK(order.orderno), NOT<br>NULL</td>
<td>-</td>
<td>Associate d<br>customer order<br>number</td>
</tr><tr>
<td>componenti d</td>
<td>VARCHA<br>R(20)</td>
<td>FK(aerocomponent.comp onentid), NOT NULL</td>
<td>-</td>
<td>Associate d<br>aerospac e<br>compone nt ID</td>
</tr><tr>
<td>producequa ntity</td>
<td>INT</td>
<td>NOT NULL,<br>CHECK(producequantity &gt;0)</td>
<td>-</td>
<td>Productio<br>n quantity</td>
</tr><tr>
<td>planstartti me</td>
<td>TIMESTA<br>MP</td>
<td>NOT NULL</td>
<td>-</td>
<td>Planned<br>start time</td>
</tr><tr>
<td>planfinishti me</td>
<td>TIMESTA MP</td>
<td>NOT NULL</td>
<td>-</td>
<td>Planned<br>completio<br>n time</td>
</tr><tr>
<td>actualstart time</td>
<td>TIMESTA<br>MP</td>
<td>NULL</td>
<td>-</td>
<td>Actual<br>start time</td>
</tr><tr>
<td>actualfinish time</td>
<td>TIMESTA MP</td>
<td>NULL</td>
<td>-</td>
<td>Actual<br>completio<br>n time</td>
</tr><tr>
<td>producestat us</td>
<td>VARCHA<br>R(15)</td>
<td>NOT NULL, CHECK IN<br>('To Be Produced','In<br>Production','Completed','S uspended')</td>
<td>'To Be Produced'</td>
<td>Productio<br>n status</td>
</tr><tr>
<td>leaderid</td>
<td>VARCHA<br>R(15)</td>
<td>FK(employee.employeeid ), NOT NULL</td>
<td>-</td>
<td>Leader ID</td>
</tr><tr>
<td>createtime</td>
<td>TIMESTA MP</td>
<td>NOT NULL</td>
<td>CURRENTTIME STAMP</td>
<td>Creation<br>time</td>
</tr><tr>
<td>updatetime</td>
<td>TIMESTA MP</td>
<td>NOT NULL</td>
<td>CURRENTTIME STAMP</td>
<td>Update<br>time</td>
</tr></table>

### 5.2.2 Process Table (process)

<table border="1" ><tr>
<td>Column<br>Name</td>
<td>Data Type</td>
<td>Constraints</td>
<td>Default Value</td>
<td>Description</td>
</tr><tr>
<td>processid</td>
<td>VARCHAR (20)</td>
<td>PK, NOT NULL, UNIQUE</td>
<td>-</td>
<td>Process ID,<br>format "PROC-<br>YYYYMM-<br>XXXX"</td>
</tr><tr>
<td>workorder id</td>
<td>VARCHAR (20)</td>
<td>FK(workorder.workorderid), NOT NULL</td>
<td>-</td>
<td>Associated work order ID</td>
</tr><tr>
<td>processna me</td>
<td>VARCHAR (50)</td>
<td>NOT NULL</td>
<td>-</td>
<td>Process name<br>(e.g., "Titanium<br>Alloy Milling")</td>
</tr><tr>
<td>processty pe</td>
<td>VARCHAR (20)</td>
<td>NOT NULL, CHECK IN<br>('Machining','Assembly','Inspecti on','Heat Treatment')</td>
<td>-</td>
<td>Process type</td>
</tr><tr>
<td>equipment<br>id</td>
<td>VARCHAR (20)</td>
<td>FK(productionequipment.equip mentid), NOT NULL</td>
<td>-</td>
<td>Associated<br>equipment ID</td>
</tr><tr>
<td>techparam S</td>
<td>JSONB</td>
<td>NOT NULL</td>
<td>-</td>
<td>Process<br>parameters,<br>e.g.,<br>{"Speed":3000,"Feed<br>Rate":0.2,"Cutting Depth":5}</td>
</tr><tr>
<td>plandurati on</td>
<td>INT</td>
<td>NOT NULL,<br>CHECK(planduration &gt; 0)</td>
<td>-</td>
<td>Planned<br>duration<br>(minutes)</td>
</tr><tr>
<td>actualdura tion</td>
<td>INT</td>
<td>NULL</td>
<td>-</td>
<td>Actual duration (minutes)</td>
</tr><tr>
<td>processst atus</td>
<td>VARCHAR (15)</td>
<td>NOT NULL, CHECK IN ('To Be<br>Executed','In<br>Execution','Completed','Abnorm ally Interrupted')</td>
<td>'To Be<br>Execut ed'</td>
<td>Process status</td>
</tr></table>

#### 5.2.3 Example of Many-to-Many Association Table: Material-Work Order Association Table (materialworkorder)

<table border="1" ><tr>
<td>Column Name</td>
<td>Data Type</td>
<td>Constraints</td>
<td>Description</td>
</tr><tr>
<td>relationid</td>
<td>VARCHAR(20)</td>
<td>PK, NOT NULL</td>
<td>Association ID, format "R-MW-XXXXXX"</td>
</tr><tr>
<td>materialbatchid</td>
<td>VARCHAR(20)</td>
<td>FK(materialbatch.batchid),<br>NOT NULL</td>
<td>Associated<br>material batch<br>ID</td>
</tr><tr>
<td>workorderid</td>
<td>VARCHAR(20)</td>
<td>FK(workorder.workorderid), NOT NULL</td>
<td>Associated<br>work order ID</td>
</tr><tr>
<td>usequantity</td>
<td>DECIMAL(10,2)</td>
<td>NOT NULL,<br>CHECK(usequantity &gt; 0)</td>
<td>Usage quantity</td>
</tr><tr>
<td>useunit</td>
<td>VARCHAR(10)</td>
<td>NOT NULL</td>
<td>Unit of<br>measurement<br>(e.g., "kg",<br>"piece")</td>
</tr><tr>
<td>usetime</td>
<td>TIMESTAMP</td>
<td>NOT NULL</td>
<td>Collection time</td>
</tr><tr>
<td>surplusquantity</td>
<td>DECIMAL(10,2)</td>
<td>NOT NULL,<br>CHECK(surplusquantity ≥ 0)</td>
<td>Remaining<br>quantity of the<br>batch</td>
</tr></table>

## 5.3 Time-Series Database Table Structure (TimescaleDB)

Based on PostgreSQL extension, a time-series table is created to store real-time equipment data. The table structure is as follows:

<table border="1" ><tr>
<td>Column Name</td>
<td>Data Type</td>
<td>Role</td>
<td>Description</td>
</tr><tr>
<td>time</td>
<td>TIMESTAMPTZ</td>
<td>Time Field</td>
<td>Data collection time,<br>accurate to milliseconds</td>
</tr><tr>
<td>equipmentid</td>
<td>VARCHAR(20)</td>
<td>Partition Key</td>
<td>Equipment ID, used for data partitioning</td>
</tr><tr>
<td>metricname</td>
<td>VARCHAR(50)</td>
<td>Tag Field</td>
<td>Monitoring metric name (e.g.,"Spindle Speed", "Energy Consumption", "Temperature")</td>
</tr><tr>
<td>metricvalue</td>
<td>DECIMAL(18,4)</td>
<td>Value Field</td>
<td>Monitoring metric value</td>
</tr><tr>
<td>unit</td>
<td>VARCHAR(10)</td>
<td>Tag Field</td>
<td>Metric unit (e.g.,"rpm", "kW·h", "°C")</td>
</tr><tr>
<td>datastatus</td>
<td>VARRCHAR(10)</td>
<td>Tag Field</td>
<td>Data status<br>("Normal"/"Abnormal")</td>
</tr><tr>
<td>processid</td>
<td>VARCHAR(20)</td>
<td>Tag Field</td>
<td>Associated process ID<br>(if any)</td>
</tr></table>

**Partitioning** **Strategy**: Hash partitioning by "equipmentid" and time partitioning by "time" (1day/partition), supporting efficient equipment data query and historical data archiving.

## 5.4 Document Database Structure (Elasticsearch)

Indexes are created to store associated information of unstructured data. The core index design is as follows:

### 5.4.1 Inspection Report Index (inspectionreport)

{

"mappings": {

"properties": {

"reportid": { "type": "keyword"}, // Report ID, associated with inspection item ID

"processid": { "type": "keyword" }, // Associated process ID

"componentid": { "type": "keyword" }, // Associated component ID

"reportname": { "type": "text", "analyzer": "ikmaxword"}, // Report name

"reporttype": { "type": "keyword"}, // Report type (Dimension Inspection/Mechanical Inspection)

"fileinfo": {

"type":"object",

"properties": {

"filename": {"type": "text"},

"fileformat": { "type": "keyword"}, // File format (PDF/PNG)

"filesize": { "type": "long" }, // File size (KB)

"storagepath": { "type": "keyword" } // Cloud storage path

了

},

"createinfo": {

"type":"object",

"properties": {

"creatorid": { "type": "keyword"}, // Creator ID

"createtime": { "type": "date", "format":"yyyy-MM-dd HH:mm:ss"},

"auditstatus": { "type": "keyword" } // Audit status

｝了

},

"contentsummary": { "type": "text", "analyzer": "ikmaxword"}, // Report summary

<table border="1" ><tr>
<td>"tags": { "type": "keyword" } // Tags (e.g., "Qualified"/"Unqualified"/"Key Process")<br>}<br>｝了<br>}</td>
</tr></table>

# VI. Data Security and Access Control

## 6.1 Permission System Design

A six-level permission system is designed based on the RBAC model, combined with the confidentiality requirements of aerospace manufacturing to achieve refined permission control:

<table border="1" ><tr>
<td>Permission<br>Level</td>
<td>Role Name</td>
<td>Typical<br>Position</td>
<td>Data Access<br>Scope</td>
<td>Core Operation<br>Permissions</td>
</tr><tr>
<td>LO</td>
<td>System Super<br>Administrator</td>
<td>IT Director</td>
<td>Full amount of data</td>
<td>Permission<br>configuration,<br>system<br>parameter<br>modification,<br>data backup and recovery</td>
</tr><tr>
<td>L1</td>
<td>Production<br>Director</td>
<td>Vice President of Production</td>
<td>Full amount of production<br>data</td>
<td>Work order<br>approval,<br>production plan<br>adjustment,<br>report viewing</td>
</tr><tr>
<td>L2</td>
<td>Workshop<br>Supervisor</td>
<td>Workshop<br>Director</td>
<td>Production<br>data of the<br>workshop</td>
<td>Process<br>assignment,<br>equipment<br>scheduling,<br>abnormality<br>handling</td>
</tr><tr>
<td>L3</td>
<td>Process<br>Engineer</td>
<td>Process<br>Specialist</td>
<td>Process data<br>related to the<br>work</td>
<td>Process<br>parameter<br>modification,<br>process standard<br>formulation</td>
</tr><tr>
<td>L4</td>
<td>Frontline<br>Technician</td>
<td>Machine<br>Operator</td>
<td>Process data<br>responsible by the individual</td>
<td>Process status<br>update,<br>equipment<br>operation data<br>reporting</td>
</tr><tr>
<td>L5</td>
<td>Auditor</td>
<td>Compliance<br>Specialist</td>
<td>Operation logs and<br>compliance<br>data</td>
<td>Log query,<br>compliance<br>report<br>generation, no<br>data<br>modification<br>permission</td>
</tr></table>

## 6.2 Full-Link Security Assurance

1. **Data** **Transmission** **Security**: The HTTPS 1.3 protocol is used for application-layer communication. Equipment data is transmitted with encryption through the MQTT-SN protocol. An SSL encrypted channel is adopted for data synchronization between databases to prevent data from being stolen during transmission.

