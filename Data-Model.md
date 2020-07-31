## Goals

* Source independent. Files can be 1) ingested to a centralized repository or 2) linked from other sources, e.g. Dropbox, Onedrive
* Quick lookup of independent files. Compound, random key for individual lookup. 
* Provide a tree structure to navigate assets. Consideration: Should assets be allowed to exist in multiple folders, or only belong to one place at a time?
* Consider filename and path to be metadata. Ie we do not need to physically move blobs/files around when reorganizing folder structures.
* Use materialized view for fast, highly scalable reader access. Prioritize massive read scale in design decisions. Use storage over compute.
* Opinionated and tactical on metadata for feature support and to maintain reasonably sized search indexes



## Individual lookup

Files are assigned an ID when ingested into the system. This is a Globally Unique ID, created with random components so that it is not predictable or easily guessable.
We pick the first part of the key as our partition key in the system, ensuring even distribution of all file records across database partitions. The second part is used as the unique file identification within the partition.

To users and api-clients, the compound ID is used, e.g. 9V7-c7UDN5J



## Materialized views

* Id lookup
* Checksum lookup

* Thumbs and previews
* Individual file information in detailed format (json) to support detail view rendering
* Tree structure (folders) with brief format (json) to support overview rendering
* Tag structure, brief format (json) to support overview rendering



## Duplication detection

Goal: help identify duplicates, goal of cleaning archive and saving storage cost

* Interactive ingestion: Warn and help with managing duplicate uploads
* Mass ingestion: Help identify and clean duplicates post-ingestion



## Comments, ideas

* Allow hiding 'trash' keywords, dictionary lookup in ingestion phase?
