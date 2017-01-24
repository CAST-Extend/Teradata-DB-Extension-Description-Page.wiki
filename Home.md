Welcome to the Teradata-DB-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Teradata Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis (for AI Admins that need to analyze applications which use Teradata DB Files).

***
>Warning: Extension described in this document is delivered as-is. This Extension is made available by CAST User Community. This Extension is governed by Open Source License. Please consider all necessary steps to validate and to test this Extension in your environment before using it in production

# 1. Description
This extension analyzes Teradata DB files.
The Extension should be used in the following situation:
* The application boundary has Teradata DB and that should be covered for Function point computation.
* This extension will process the Teradata DB DDL statements and generates output as an Oracle DB cast extractor delivery output format  .

## 1.1 Version
 
* Version: 1.0.0
* Date: 15 Nov 2016 
* Key notes: Base Version

## 1.2 Use Cases

* Technology: Teradata
* Techno type: DB
* KD: Yes
* FP count: Yes
* Sizing: Yes
* Quality: Yes

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives list of CAST AIP configuration where Extension has been implemented

|CAST AIP Release   | Has previously worked |  In version of Extension |
| ------------- | ----------------- |  ------------------ | -------------   |
| 8.1  | Yes   | Current version (V1.0.0)   |
| 8.0   | Yes   | Current version (V1.0.0)   |
| Quality Rules   | Yes (for CSS)(PL/SQL rules)   | Current version (V1.0.0)   |

## 2.2 Other Technology Compatibility
Nothing Specific
 
## 2.3 Recent Implementation
 
* Date: November 2016
* Cast version: 7.3.x
* Extension version: v1.0.0
* Key notes: Base Version

# 3. Prerequisites and Installation

# 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension: 
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to Use

## 4.1 Features and Environment
* Preprocessing the DB code with his extension will convert Teradata code to PL/SQL format
* All the Quality rules, Objects, Links of PL/SQL are applicable
* The extension can be used when you have Teradata DB as backend
* Preprocessing to be done before packaging
* Code to be packaged as an Oracle delivery output

## 4.2 Analysis Strategy
The extension preprocess Teradata DB code and convert it to the format of Cast Oracle Extractor delivery output format 
Analyze the code as an Oracle DB.

## 4.3 Extension of Technology Coverage, with UA/UI
### Packaging and delivering source code of specific technology
The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
The source code for Teradata DB need to be delivered with the following file extensions:

| Source code type   | Required extension  |  Mandatory/Optional  | Comments  |
| ------------- | ----------------- |  ------------------ | -------------   |
| DDL   | *.txt   | Mandatory   | these file contains the definition of DB objects   |

At typical source code delivery would look like the following:

| Sample file received   | Typical size  |  Description  | 
| ------------- | ----------------- |  ------------------ | 
| Appname.schema   | 0.5MB-1 MB   | Export of all objects definition   |

### Provide the DB code(.txt file) in "Teradata" folder under source code directory

### Pre-processors for UAs/UIs

Pre-processing : following steps are required to pre-process the source code for a correct analysis:

* Go To Tools -> Preprocessor folder
* Open Teradata_PP.bat file
* Set the parameters
  * TERADATA_DIR:[INPUT .TXT PATH]
  * UI_FILE: location of PP output
  * REPORT: log file location
  * Teradata_PL: set the path of "Teradata_V1.pl" file
* Double click on Teradata_PP.bat , batch file and look for correct execution in Windows Console
* It will create the files  Output folder location. Check for output results, it mainly consists of object definitions
* Check for the Pre-processing report in Reports folder, whether Pre-Processing is successful or not

### Analyzing source code of specific technology
* Teradata code will be analyzed as Oracle PL/SQL objects
* All the objects,links, Quality Rules of Oracle PL/SQL will be applicable .

## 4.4 Documentation History
Not Available

# 5. What results can be expected
Once the analysis/snapshot generation has completed with the preprocessed code. The following objects, links will be available in CAST Enlighten/TCC.

## 5.1 Outputs
* Expected Output of this extension is to have the DB source in the form of Oracle Extractor Delivery Output .(one *.uaxdirectory,and one *.src/*.uax file for each object)
* Once the analysis/snapshot generation has completed with the preprocessed code. The following objects, links will be available in CAST Enlighten/TCC.

## 5.2 Objects
All PL/SQL Objects applicable

## 5.3 Links
All PL/SQL Links applicable

## 5.4 Quality Rules
All PL/SQL Quality rules applicable

# 6. Known Limitations
Nothing specific 

## 6.1 Limitations
A few Teradata syntax is not supported. Please check the logs for warning messages

## 6.2 Possible Evolutions
No planned activities

# 7. Components Present in the Package
Only PREPROCESSOR is present which converts Teradata DB code to "Oracle Extractor delivery output" format.

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.

 
