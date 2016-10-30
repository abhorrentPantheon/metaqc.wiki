# Introduction

metaqc offers a method for tracking the performance of Gas Chromatography-Mass Spectrometry (GC-MS) instruments by using a defined instrument Quality Control sample (iQC mix) to identify the change in peak area and intensity of compounds over time, and produce a report indicating those items which are diagnostic of instrument condition.

# Requirements

* GNU/Linux based operating system
* [PyMS](https://code.google.com/archive/p/pyms/) -- Peak identification, integration
* pdf2latex -- Report creation
* sqlite3 -- Database management
Note that PyMS has its own dependencies, and as such these are inherited by metaqc.

# How to use metaqc

The first step to creating a local installation of this tool is to install PyMS into the /x/ folder on the machine.

Once the PyMS installation has been validated, checkout this project into the same /x/ folder, which will create the metaqc project folder.

Edit the configuration file for metaqc, most notably changing the instrument paths and mail settings values.

At this point metaqc should be ready to run. You can run it by issuing: python /x/metaqc/picker/proc.py Alternatively, metaqc can be set up as a cron job to run the same call on a regular basis.

# How metaqc works

There are three modules in metaqc: 
* gcqc -- which does the bulk of the work 
* mailer -- which sends the reports by email 
* picker -- the module which determines if a file needs to be processed, and if necessary calls the other two modules to do the work.

These three modules each read configuration settings from the database file.

The picker module selects which file(s) needs to be processed, and calls the gcqc module to process the file(s). Once the file has been processed, the picker module calls the mailer module to convert the report to a .pdf document and emails the .pdf to the instrument operators.