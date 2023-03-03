From: Paul Rustomji

To: S-102 Project Team

Re: S-102 file size resources

Attachment 1: [S-102 File Size Model (pdf)](https://drive.google.com/file/d/1z7FaJa4WcvC-t53P1uDHIGEgFld5vDgo/view?usp=share_link)

Attachment 2: [S-102 File Size Isolines (pdf)](https://drive.google.com/file/d/13McUhc8-FUYq1OYnSHeXzkg74u6C6K4R/view?usp=share_link)

Attached are two PDF files I have derived to answer my own questions about _how big_ S-102 file sizes are likely to be. Here in Aus we are trying to scheme up some S-102 test data sets but are unlikely at this stage to follow a regular gridded product boundary model. More likely will be odd shapes matching particular user needs (e.g., choke points or difficult to navigate pilotage areas). But need to be cognisant of what volumes of data are associated with different S-102 cell resolution/areal extent combinations and what can be managed in the maritime world (still talking in the low 1-30 MB range rather than hundreds of MB range, I presume).

So using one test data set, I’ve exported Caris CSAR files (with an uncertainty band of fixed value of 5.15 m) to .h5 format for a fixed geographic area, after regridding at progressively coarser resolutions.  There is (as expected) a log-log linear relationship between area specific file size and grid resolution.  Which I have then back calculated _areal coverage_ for a given file size and resolution combination (see the file size isolines pdf).

It's in metric units; sorry.

Paul