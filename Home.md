## Welcome to the DtfParser wiki!

This code parses a file in DTF7.3 V3.1 format, which is used to import/export addresses from council LLPGs. This is then loaded into a number of database tables: 

* BLPU
* LPI
* Street Record
* Street Descriptor

When joined together, these tables provide all basic address details.

The app handles delta files too, which contain changes to the LLPG.

It's a command line app written in .Net and uses Sql Server, although it has intentionally written to make it easy to port to another language/database.

