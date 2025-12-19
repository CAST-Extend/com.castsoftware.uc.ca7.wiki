Welcome to the com.castsoftware.uc.ca7 wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [Sample screen-shot from Imaging System](#imaging)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension provides custom Analyzer for CA-7 source code.     

<a name="situation"></a>
# In what situation should you install this extension?
When your Mainframe application contains CA-7 scheduler source code, and you want to determine which JCL job is referenced in the active CA-7 Jobs.     


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.3.16, and will be also in future versions.
It relies on Extension SDK and Universal Analyzer.      

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

TOBE


<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Get the CA_7 files delivered in ASCII or UTF-8 format.     
Make sure to have the .ca7 file extension.    
The files are the **output** of the **LJOB command**. See reference documentation on [LJOB command](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-mainframe-software/automation/ca-workload-automation-ca-7-edition/11-3/using/commands/command-descriptions/ljob-command.html).
These files must have the following sections :    
* 	Line 4:   JOB    ----JCL----   SYSTEM  USR MAIN PROSE  SCHED  --NUMBER OF-   LAST-RUN   
* 	Line 9:        --------------------------- JOB INFORMATION ---------------------------  
* 	Line 23:   ----------------- TRIGGERED BY JOBS/DATASETS/NETWORKS ------------------ 
* 	Line 26:   --------------------------- TRIGGERED JOBS ----------------------------  
* 	Line 32:   --------------------------- SUCCESSOR JOBS ----------------------------  

* Perform a normal Mainframe Analyzers analysis for the JCL part.
* Add a custom Universal Analyzer Analysis Unit for CA7 source code.     

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       

Create manually a custom Analysis Unit, of type Universal Analyzer, for CA7 language

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:

** Universal Analyzer analysis unit log     
located in Log Root Directory subfolder with name Run_Analysis_only_NNN or Take_a_snapshot_of_NNN. Log file name CA7_36335-20191119-183608.castlog.   

Watch for any parsing error, TraceBack, etc...     
Watch also for the final statistics displayed at end of log from report code:      
`        log.info("CA7 Analysis Completed")`    
        `log.info("Statistics")`     
        `log.info("----------")`     
        `log.info("Jobs: %d" % len(self.jobs))`     
        `log.info("Referred Jobs: %d" % len(self.referredJobs))`     
        `log.info("Sections: %d" % len(self.sections))`     
        `log.info("Links: %d" % len(self.links))`     

  
** End Application log     
located in Log Root Directory subfolder with name Run_Analysis_only_NNN or Take_a_snapshot_of_NNN. Log file named ApplicationExtensions-20191119-183605.castlog 

* Check the Universal Analysis Unit content from CMS (right-click) Excute / View analysis unit content      
Check if the count for each object type is as expected.     

<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
## List of custom objects
| icon       | object type id  | object type     | Comment                                                         | 
| -----------|:----------------|:----------------|:----------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca7/master/CA7Section.ICO" width="32" height="32">| 2114006         | CA7 Section     |  bla                                                            |
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca7/master/CA7Job.ico" width="32" height="32">| 2114007         | CA7 Job         |  bla                                                            |
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca7/master/CA7ReferredJob.ico" width="32" height="32">| 2114008         | CA7 Referred Job|  bla                                                            |


<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| callLink        | CA7 Job         |  CA7 Referred Job|  bla                                                |
| referLink       | CA7 Job         |  CA7 Referred Job|  bla                                                |
| fireLink        | CA7 Job         |  CA7 Referred Job|  bla                                                |
| monitorLink     | CA7 Job         |  CA7 Referred Job|  bla                                                |
| callLink        | CA7 Job       |  Mainframe JCL Job |  for any existing JCL job analyzed by Mainframe Analyzers     |                        
| callLink        | CA7 Job       |  Mainframe JCL Job |  Missing JCL job created when not found in Mainframe job results|

<a name="graphical"></a>
## Sample graphical view in Enlighten

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca7/master/CA7_Enlighten_GV.png)

<a name="imaging"></a>
## Sample screen-shot from Imaging System

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca7/master/CA7_Imaging_System.png)

<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- not known    

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version

## Version 1.0.1 Release Notes
* Same content, plugin.nuspec modified to provide better URLs from CAST Extend portals.    

## Version 1.0.2 Release Notes
* added discoverer   
## Version 1.0.3 Release Notes
* added Linux compatibility
## Version 1.0.4 Release Notes
* fixed bug
## Version 1.0.5 Release Notes
* fixed bug