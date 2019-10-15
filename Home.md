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
none.        
Perform a normal Mainframe Analyzers analysis for the JCL part.
+ Add a custom AU for CA7 source code.     

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       

Create manually a custom Analysis Unit, of type Universal Analyzer, for CA7 language

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:

TOBE


<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
## List of custom objects
| icon       | object type id | object type     | Comment                                                         | 
| -----------|:----------------|:----------------|:----------------------------------------------------------------|
| 1          | 2   |  3|  bla                                                |

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| matchlink        | COBOL Program  |  PLIMainProcedure |  bla                                                |

<a name="graphical"></a>
## Sample graphical view in Enlighten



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

