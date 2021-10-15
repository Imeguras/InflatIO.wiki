# InflatIO wiki
_A wiki for lurker developers and foreign users_

### Index
1. [Introduction](#introduction)
2. [For users](#for-users)
   1. [Overview on how it all works](#overview-on-how-it-all-works)
3. [For developers](#for-developers)
   1. [Common Project specific naming conventions](#common-project-specific-naming-conventions) 
### Introduction
---

InflatIO is a software environment that enables users to see how certain products, commodities or services value variates over time, this hopefully will allow to see patterns after for example a policy change. As of 15-10-2021 its heavily focused on Portuguese Franchises as this provides an easy target for scrapping scripts.

### For users 
---

This section of the wiki aims to help those who are interested in using the project

#### Overview on how it all works

### For developers 
---

This section of the wiki aims to improve consistency between developers and also share information for those who haven't picked up certain sections of the project. Hopefully it will save a lot of time on understanding or explaining certain features or implementations of the environment

#### Common Project specific naming conventions 
##### Database
Tables, Views and Columns are to be named in english starting with a lower case
Functions are to be 
References to other entities such as those related to foreign key's are to be made before the short description of the column like the following: 
`foreigntable_id`, Where *foreigntable* represents a table different to that where this column is held and id represents a description that induces other developers that id is a unique identifier 
On Views, when is sufixed with a ":" separator so it causes