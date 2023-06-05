# **Abstract**

The Hospital Management System is a comprehensive database system designed to
streamline and automate the operations of a hospital. It provides efficient management
of departments, doctors, patients, and various aspects of hospital administration. The
system maintains a relational database schema consisting of several interconnected
tables, each storing specific information related to departments, doctors, patients, and
rooms.
The key tables in the system include the DEPARTMENT table, which stores details
about different hospital departments, such as department name, location, and facilities.
The ALL_DOCTORS table stores information about all doctors working in the hospital,
including their unique identity numbers and associated departments. The DOC_REG
table focuses on regular doctors and includes personal details like name, qualification,
address, phone number, salary, and date of joining.
In addition, the system tracks doctors who are called on-call when additional medical
assistance is required. This information is stored in the DOC_ON_CALL table, which
captures details such as name, qualification, fees per call, and payment due. The
PAT_ENTRY table records patient information when they arrive for check-ups, including
patient number, name, age, sex, address, city, phone number, entry date, the doctor
referred to, diagnosis, and department name.
The PAT_CHKUP table stores details of patient check-ups, including the patient number,
doctor number, date of check-up, diagnosis, treatment, and status. Depending on the
status, further information is stored in related tables. If the patient is admitted, details are
recorded in the PAT_ADMIT table, including patient number, advance payment, mode
of payment, room number, department, date of admission, initial condition, diagnosis,
treatment, and attending doctor. Discharge details are stored in the PAT_DIS table,
including treatment given, advice, payment, mode of payment, and date of discharge.
Regular patients' information is maintained in the PAT_REG table, which includes the
date of visit, diagnosis, treatment, medicine recommended, and treatment status. For
patients who undergo surgery, the PAT_OPR table records details such as patient
number, date of admission, date of operation, operating doctor number, operation
theater number, type of operation, patient's condition before and after the operation, and
treatment advice.
The ROOM_DETAILS table contains information about all rooms in the hospital,
including room number, room type (general or private), and status (occupied or not). If
a room is occupied, it also stores the patient number, patient name, and charges per
day.
Overall, the Hospital Management System ensures efficient management of hospital
operations, enabling effective tracking of departments, doctors, patients, and room
occupancy. The relational database schema and associated constraints ensure data
integrity and consistency throughout the system, facilitating smooth and organized
hospital administration.


***

# **Introduction**

Hospital management system (HMS) is a computerized system that manages various
aspects of a hospital's operations, including medical, financial, administrative, and legal.
It is designed to streamline hospital operations, improve patient care, and optimize
resource utilization. The HMS software enables healthcare providers to manage patient
data, appointments, billing, inventory, and other operational activities in an efficient and
organized manner.
The main objective of HMS is to provide accurate, timely, and relevant information to
healthcare providers, patients, and hospital administrators. This system is designed to
improve patient care and safety, reduce medical errors, and increase the efficiency of
hospital operations. It helps doctors and nurses to manage patient data, including
medical history, diagnoses, treatments, and medications, and provide better care to
patients. HMS also provides tools for billing and insurance claims management,
inventory management, and human resource management, among other functions.
The aim of this project is to develop a Hospital Management System for XYZ Hospital,
a multi-specialty hospital with numerous departments, rooms, doctors, nurses,
compounders, and other staff. The project will involve the development of a database
system to maintain records of various hospital entities such as departments, rooms,
doctors, regular patients, patients admitted to the hospital, the check-up of patients done
by the doctors, patients that have been operated on, and patients discharged from the
hospital.



***

# **Entities**

* Departments
* Rooms
* Doctors
* Patients
* Admitted patient
* Discharge patient
* Indoor patient
* Outdoor patient
* Nurses
* Staff
* Checkup


***

# **Relationships**

• A department can have many doctors
• A patient can be referred to a department by a doctor
• A room can belong to a department
• A room can have multiple patients admitted to it.
• A patient can have multiple medical records and can be associated with multiple doctors.
• A doctor can work in only one department
• A doctor can be a regular doctor or a call-on doctor
• A doctor can perform many check-ups
• A patient can be admitted to only one room
• A patient can be admitted to only one department
• A patient can be treated by only one doctor at a time
• A patient can have only one discharge record
• A patient can have multiple check-ups and treatments
• A checkup is performed by only one doctor on a patient
• A patient can have multiple check-ups and treatments
• A nurse can be associated with multiple patients.


***

# **Departments**
## Attributes:
• Depatment id (pk)
• Department name
• Department location
• Facilities available
# Rooms
## Attributes:
• Room id (pk)
• Room type
• Department id (fk)
# Doctors
## Attributes:
• Doctor id (pk)
• Doctor type
• Doctor name
• Department id (fk)
# Patient
## Attributes:
• Patient id (pk)
• Patient name
• Patient age
• City
• Phone number
• Entry date
• address
• Doctor id (fk)
• Department id (fk)
# Admitted Patient
## Attributes:
• Admission id (pk)
• Patient id (fk)
• Mode of payment
• Advance payment
• Room number (fk)
• Deaprtment id (fk)
# Discharge patient
## Attributes:
• Discharge id (pk)
• Treatment given
• Treatment advice
• Date of discharge
• Patient id (fk)
# Nurse
## Attributes:
• Nurse id (pk)
• Nurse name
# Checkup
## Attributes:
• Checkup Id (pk)
• Patient id (fk)
• Doctor Id (fk)
• Date of checkup
• Treatment
• Status
# Staff
## Attributes:
• Staff id (pk)
• Staff name
# Doctor on call
## Attributes:
• Doctor id (pk)
• Doctor name
• Qualification
• Fees per call payment
• Address
• Phone number
# Indoor patient
## Attributes:
• Patient id (pk)
• Room number
• Bed number
• Admitting date
• Discharge date
• Treatment plan
• Diagnoses and medical conditions
# Outdoor patient
## Attributes:
• Patient id (pk)
• Date of visit
• Reason for visiting
• Attending physician
• Treatment plan


***


# **ERD DIAGRAM**


***

# **Relational schema**


***

# **Steps to convert Erd to relational schema**
* Identify the entities: Look for all the entities in the ERD. Each entity will correspond to a table in the relational schema.
* Define the attributes: For each entity, determine the attributes associated with it. These attributes will become the columns of the respective tables.
* Identify primary keys: Identify the primary key for each table. The primary key uniquely identifies each record in the table.
* Establish relationships: Identify the relationships between entities. Relationships can be one-to-one, one-to-many, or many-to-many.
* Represent one-to-many relationships: If there is a one-to-many relationship between two entities, such as a department having multiple doctors, add a foreign
* key column in the "many" side table to reference the primary key of the "one" side
* table.
* Represent many-to-many relationships: If there is a many-to-many relationship between two entities, create a separate table to represent the relationship. This
* table will include foreign keys to reference the primary keys of the two entities
* involved.
* Normalize the schema: Apply normalization techniques to ensure the relational schema is free from redundancy and anomalies. This step involves breaking down tables further and establishing relationships based on functional dependencies.
* Define constraints: Define constraints for the tables based on the requirements and constraints mentioned in the ERD. This includes primary key constraints,
* foreign key constraints, uniqueness constraints, and other necessary constraints.
* Review and refine: Review the relational schema for completeness and correctness. Refine the schema if necessary to ensure it accurately represents the information in the ERD and satisfies the requirements.
* In this Erd diagram first we identify every entity then we identify all the attributes of this entity.
* Also we check if its primary key or not.
* We check if the attributes are divided in sub attributes which is called composite attributes then we only write sub attributes.
* We also check multivalued attributes and make a new table for them.
* Then we find the cardinalities of all the entities their relations.
* If its many to many then we convert into a new table.
* If its many to one then we take a foreign key from one table to another.
* If its one to one then we add foreign key in any table that we need.


***

# **Conclusion**
In summary, the Hospital Management System will provide an efficient and effective
way of managing the hospital’s records. The system will enable the hospital to keep
track of various entities such as departments, rooms, doctors, nurses, compounders,
and patients, and streamline their activities. The system will also enable the hospital
to generate reports, analyze data, and make informed decisions.