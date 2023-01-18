# Assignment
The goals of the assignment is to make a data visualisation that shows users how much information in an archive is digitalised and available on the nationaal archief website. This aids to make users aware of the amount of information available and maybe prompt them to take their research further than looking online. 

The data needed for this visualisation is:

1. Know how many archives and documents are available in a certain subject
2. Know how many of the documents are available online
3. Know how many of the documents are not available online
4. Make these numbers a percentage


## Archive structure and access
All data from Nationaal Archief is available via Open Data. Using OAI-PMH you can make a call or fetch an xml file. You can use preset verbs to get the specific information that you need. documentation is available [here](https://www.nationaalarchief.nl/onderzoeken/open-data/archiefinventarissen-digitale-objecten-en-scans-van-archieven) in Dutch.

This returns a single XML file for the archive entry you searched for. You can then transform the data so it's readable in your browser and filter on specific XML tags to retrieve the data you need.

## Open data
Data that does not contain any classified information (information about people who might still be alive). Is available using the API. How much of it is available depends on how old the information usually is.

## Tasks
I spent week 1 trying to understand the basics of XML API's and how to use them. I watched videos and tried some things. My goal was to log the amount of available files in the XML in my console. This worked