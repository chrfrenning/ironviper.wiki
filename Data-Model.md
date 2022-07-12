## Goals

* Source independent. Files can be 1) ingested to a centralized repository or 2) linked from other sources, e.g. Dropbox, Onedrive
* Quick lookup of independent files. Compound, random key for individual lookup. 
* Provide a tree structure to navigate assets. Consideration: Should assets be allowed to exist in multiple folders, or only belong to one place at a time?
* Consider filename and path to be metadata. Ie we do not need to physically move blobs/files around when reorganizing folder structures. 2022: Debating this. Migrating off the system would be much easier if a folder structure with filenames is maintained.
* Use materialized view for fast, highly scalable reader access. Prioritize massive read scale in design decisions. Use storage over compute.
* Opinionated and tactical on metadata for feature support and to maintain reasonably sized search indexes


## Forest table

Will hold multiple trees, most notably the folder tree (which is the primary tree for organization of files).

|Field|Example|Description|
|-|-|-|
|PartitionKey|folder||
|RowKey|3TZ9qL7KGf|system unique id|
|Name|photos|folder name with file system naming constraints|
|Parent|Nk3E9oeo3|ID of the parent node|
|...|n/a|Various metadata to be added later|

## Leaves table (rename to treeitems?)

|Field|Example|Description|
|-|-|-|
|PartitionKey|tree-node-id, ie folder-id from RowKey in the forest table||
|RowKey|27j-S6fvV2o|file id|
|...|n/a|Copy of all fields from the files table except the large metadata fields exif, iptc and xmp|

## Files table

|Field|Example|Description|
|-|-|-|
|PartitionKey|27j|Unique id part 1 (three characters)|
|RowKey|27j-S6fvV2o|Full unique id|
|Timestamp|2022-07-08T05:02:32.3808089Z|Last change to record|
|created_time|time the asset was created|
|exif||the exif block of the file|
|ext|jpg|file type extension|
|it|2022-07-08T05:02:32.3808089Z|ingestion time, when was file uploaded|
|md5|f3f49da5ce0710f07bb63f0bdf5b3d1f|checksum of file content|
|modifified_time|modified time of the asset|
|name|DCS15444|the file name w/o extension|
|path|/photos|the full path to the asset|
|pvs|`[["https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_sq100.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_w400.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_h400.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_hd.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_1600.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_800.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_600.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_400.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_200.jpg", "https://ironviper00b6e128.blob.core.windows.net/pv-store/q8K-HA3q6V8_100.jpg"`]]|array with info on thumbs and previews|
|sha256|0b2f22c74aa8045263ca2df82fe9a97f72036b7264c183c522c4969db326f9af|checksum of file content|
|uid|d3140da274494ce8affb788ffa76e448|globally unique id for this file record|
|url|https://ironviper00b6e128.blob.core.windows.net/file-store/aja/DSCF0197.JPG|original blob location|
|xmp|`<?xpacket begin="﻿" id="W5M0MpCehiHzreSzNTczkc9d"?><x:xmpmeta xmlns:x="adobe:ns:meta/" x:xmptk="XMP Core 5.1.2"> <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">  <rdf:Description rdf:about=""    xmlns:photoshop="http://ns.adobe.com/photoshop/1.0/"    xmlns:photomechanic="http://ns.camerabits.com/photomechanic/1.0/"    xmlns:xmp="http://ns.adobe.com/xap/1.0/"    xmlns:aux="http://ns.adobe.com/exif/1.0/aux/"   photoshop:DateCreated="2013-12-29T14:55:11+02:00"   photomechanic:ColorClass="0"   photomechanic:Tagged="True"   photomechanic:Prefs="1:0:0:002849"   photomechanic:PMVersion="PM5"   xmp:Rating="0"   aux:ImageNumber="2849"/> </rdf:RDF></x:xmpmeta><?xpacket end="w"?>`|xmp block|


## Individual lookup

Files are assigned an ID when ingested into the system. This is a System Unique ID (contract to globally unique id; allowing it to be shorter for convenience and looks), created with random components so that it is not predictable or easily guessable.
We pick the first part of the key as our partition key in the system, ensuring even distribution of all file records across database partitions. The second part is used as the unique file identification within the partition.

To users and api-clients, the compound ID is used, e.g. 9V7-c7UDN5J

Ids for other objects in the system (nodes, vertices) will use a different pattern, so that the system can easily identify individual files and look them up.

#¤ Tree structure (folder structure)

We maintain a tree structure for all files, with the same constraints as a regular file system:

1. File names must be unique in each node
1. Restrictions on characters for file names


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
