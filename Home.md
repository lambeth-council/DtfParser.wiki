## Welcome to the DtfParser wiki!

This project loads data in DTF7.3 format into a database. 

DTF7.3 is the Data Transfer Format specification used by local councils to export their address data from their LLPG, matching BS 7666:2006.

The data is loaded into a set of database tables making it easy to list all the addresses and use sql to query them.

Addresses are made up of BLPUs, LPIs and Street Descriptors - standard parts of the LLPG.

It can performs deltas on the data, as the DTF lines are marked Insert, Update or Delete.

The project uses a command line Visual Studio 2015 project with .Net 4.5.2 and Sql Server 2008 R2 and has been designed to be easy to port to different versions/technologies.


