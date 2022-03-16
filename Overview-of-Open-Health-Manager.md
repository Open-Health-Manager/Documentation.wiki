The mission of **Open Health Manager** is to empower individuals, families, and communities to better manage their own health through primary self-care.

Key enablers of the Open Health Manager include:
* A complete and integrated Standard Patient Health Record
* A simple and actionable care plan, viewable by all stakeholders (patient, care team, payers, etc.)
* Data sources that feed data (via Patient Data Receipts) to the Standard Patient Health Record
* Digital health services (that access patient data via a Patient Data Access API) and enable primary self-care
* A Patient Data Use Agreement that gives the patient ownership of a local copy of their health data


[open-health-manager.pdf](https://github.com/Open-Health-Manager/Documentation/files/8258319/open-health-manager.pdf)


## Related Definitions

**Patient Data Manager:** An entity that supports acquisition, aggregation, curation, sharing and management of patient’s health data on behalf of the patient.

At a minimum, a Patient Data Manager must be able to:
* Acquire patient’s health data across all data sources (initially and on a continual basis)
* Aggregate and save raw inputs of the patient’s health data
* Secure the patient’s health data
* Accept patient annotations on patient’s health data
* Clearly maintain and delineate the raw data to ensure data integrity
* Curate patient’s health data into a single, computable longitudinal health record
* Manage sharing of patient’s health data with third parties under patient control
* Share partial sections of the patient’s health data
* Revoke sharing at any time
* Maintain an audit log that the patient can access at any time
* Transfer patient’s health data to another Patient Data Manager
* Transfer or donate patient’s health data at time of patient death
* Securely delete all patient’s health data upon request of the patient

**Patient Data Use Agreement:** A contract between a patient and Patient Data Manager conveying patient ownership of their health data authorizing the Patient Data Manager to manage the patient’s health data on behalf of the patient and holding the Patient Data Manager accountable for breach or malfeasance.

**Standard Patient Health Record:** A complete, integrated and computable record in a standard representation that contains all the data relevant to an individuals health and healthcare.

**Patient Data Receipt:** A receipt generated at the result of every health transaction for the purposes of sending it to a Patient Data Manager to update the Standard Patient Health Record.

**Patient Access APIs:** A set of Application Programming Interfaces (API) that provide a standard way for a service to interact with the Standard Patient Health Record.




