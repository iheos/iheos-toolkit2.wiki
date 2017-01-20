Two things to know about system selection:

## Initiating Gateway vs Combined Initiating Gateway
and Responding Gateway vs Combined Responding Gateway

If you are selecting a Initiating Gateway, **always** choose from the _Combined Initiating Gateway_.  Selections made to the regular Initiating Gateway list will always fail.

If you are selecting a Responding Gateway, **always** choose from the _Combined Responding Gateway_.  Selections made to the regular Responding Gateway list will always fail.

## System names

Gazelle defines system names for use at Connectathon. When they are loaded into toolkit must be split into multiple toolkit systems (Toolkit and Gazelle architectures are different). Toolkit adds a suffix to the name. Here are the suffixes used:

- REC - Document Recipient

- ROD - Registry that accepts Register ON Demand transaction

- IDS - Imaging Document Source

- EMBED - Embedded Repository

- ODDS - On Demand Document Source

The name assigned to your system in Gazelle will be used as a toolkit system name to hold all other configurations.