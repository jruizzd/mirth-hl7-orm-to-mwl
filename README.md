## HL7 ORM to MWL

# Overview

This project demonstrates a basic healthcare integration workflow using Mirth Connect.

An HL7 ORM (Order Message) is manually created in Notepad and placed into an input directory. Mirth Connect reads the HL7 message, processes the data using a JavaScript Transformer, and generates a simplified Modality Worklist (MWL) output file.

The project simulates how radiology orders are received and transformed into information that can be used for imaging workflows.

# Workflow

Notepad
↓
HL7 ORM Message
↓
HL7_In_1 Folder
↓
Mirth Connect File Reader
↓
JavaScript Transformer
↓
MWL_Out Folder

# Project Components

HL7 Message Creation
An HL7 ORM message was manually created using Notepad and saved as an .hl7 file.

Example:

MSH|^~\&|EMR|HOSPITAL|RIS|RAD|202611221000||ORM^O01|1001|P|2.3
PID|1||1001^^^HOSPITAL||DOE^JOHN||19900101|M
PV1|1|O|ER
ORC|NW|ORD12345
OBR|1|ORD12345||CTHEAD^CT Head Without Contrast
The file is placed into:

HL7_In_1
for processing.

# Mirth Connect Processing

The File Reader connector monitors the input directory and reads the HL7 order message.

The JavaScript Transformer extracts:

Patient ID (MRN)
Patient Name
Date of Birth
Sex
Accession Number
Procedure Description
Location
The information is then reformatted into a simplified worklist file.

MWL Output
The transformed information is written to:

MWL_Out
Example output:

PatientID=1001
MRN=1001
PatientName=DOE^JOHN
DOB=19900101
Sex=M
Accession=ORD12345
Procedure=CT Head Without Contrast
Location=ER

# Technologies Used

Mirth Connect 4.5.2
HL7 v2.x
JavaScript
File Reader Connector
File Writer Connector
Notepad
GitHub
Skills Demonstrated
Healthcare Integration Concepts
HL7 Message Processing
Mirth Connect Channel Development
JavaScript Transformation
File-Based Interface Design
Radiology Workflow Simulation
HL7 ORM to MWL Data Transformation
