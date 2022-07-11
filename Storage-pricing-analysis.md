Trying to assert pricing options for professional photographers storing a library of 20TB of RAW files.

Definitions: I am using the terms __cloud services__ for integrated services such as Dropbox, and __cloud platforms__ for platform services only accessible through APIs or specialized tools such as Amazon Web Services to separate the two categories.

This is an early draft.

Note (Mar 31,2022): GCP just announced a change to pricing models, with impact to nearline and coldline storage. Tables below need to be updated and this may shift towards a less favorable picture for GCP compared to the other hyperscalers.


### Physical storage, one copy

The "I'll just store in the drawer" approach is more common than you think.
I'm choosing the [LaCie Rugged 4TB USB-C from Amazon](https://www.amazon.com/LaCie-Rugged-USB-C-External-Portable/dp/B01MSSJ32J/) which is not the cheapest, but works well with both Mac and PC. Ie: There are cheaper options available, however I frequently see people choosing this option. Currently priced at $154. We need five of these.

There are some hidden costs to this:
1. Management of drives, but this is second nature to most photographers as of now
1. You anyway need an online presence or sharing service to share photos with clients

|Item|Upfront|Monthly|
|---|---|---|
|LaCie Rugged 4TB|5 x $154 = $770|$0|



### Physical storage, two copies

The most used option, maybe? Using same disk as above, cost is simply doubling with this approach.

In addition to hidden costs mentioned above, you also get:
1. Time and transport costs to/from secondary location
1. Possibly backup software or time needed to learn free sync utilities
1. Time to sync - there are complexities to this - and needs strict routines to be a "real" backup

|Item|Upfront|Monthly|
|---|---|---|
|LaCie Rugged 4TB|10 x $154 = $770|$0|



### Cloud services

|Name|Monthly fee|Comments|
|---|---|---|
|Dropbox|n/a|Dropbox stops at 3TB at $16.58/month|
|Dropbox for for Business|$60|Advanced Plan for 3+ users allow unlimited storage|
|Onedrive|n/a|Onedrive for consumers stops at 1TB at $6.99/month (includes Microsoft Office).|
|Onedrive for Business|$50|Onedrive for Business is available with Unlimited Storage (up to 25 TB per library) at $10/user/month when you have >=5 users, but lacks features such as Albums and is not directly comparable to consumer Onedrive.|
|Google Drive|$199.99|Users must convert to Google One to extend to 20TB option, max 30TB in current pricelists.|
|G-Suite|$56|Google Suite for Business for 5 Users trigger Unlimited cloud storage. Individual users can extend their individual accounts at pricing comparable to Google Drive for consumers (20TB: 199.99/month) |

One conclusion here is that we are not exactly comparing apples to apples - Microsoft includes Office, Google includes G-Suite. Most photographers will need (at least?) one of these packages anyway.

**Remarks**
* I have not read the Terms and Conditions of the services in detail. There may be limitations in bandwidth, upload speed, download restrictions, etc. Work to be done.
* Microsoft's approach of a manual support process to release storage in 25TB increments is disturbing. Therefore, G-Suite seems to be the only viable option for storage beyond 20TB.
* I have not tested any of these services with this amount of data. It is not unthinkable that a very large amount of files, beyond what normal users would have, can cause issues with their user interfaces, clients, syncing times, and so on. (This is one of the arguments towards the cloud platforms, they are proven during extreme conditions.)


### Cloud platforms

It is hard to directly compare cloud platforms to both classical harddrives and cloud services. First, they offer built in security. I.e. Azure stores your data in three copies as a minimum.

I have chosen the cheapest online and archive storage from all vendors to compare. It is not viable to have all storage in archive mode.

Hidden cost:
* Retrieval cost from archive storage + time to wait for restore
* Download bandwidth - usually neglible when comparing to "offline" storage on harddrives

|Name|Hot Storage|Cold Storage|Archive Storage|
|---|----|---|---|
|Azure|425.98|311.30|20.28|
|AWS|471.04|256.00*|81.92|
|GCP|409.60|204.80**|24.576|

\* AWS has an auto-tiering option which is interesting for photo-storage but not included in this comparison.
\** GCP has nearline and coldline options, chosen Nearline in table above. Coldline is 81.92/month. TODO: understand differences.

Remark: These services are proven for large-scale storage and access. There are no terms and conditions hindering you, but you will be charged for all use and access (although these costs are neglible compared to the raw storage cost over time).

## The long run
Most photographers will store a large part of their collection through their entire career, even if most files are accessed very infrequently. What does the above numbers look like in the long run?

|Option|3 Years|5 Years*|20 Years*|
|---|---|---|---|
|Harddrives, 1 copy*|$770.00|$1 540.00|$3 080.00|
|Harddrives + backup*|$1 540.00|$3 080.00|$6 160.00|
|G-Suite|$2016|$3 360.00|$13 440.00|
|Azure Cold|$11 206.80|$18 678.00|$74 712.00|
|Azure Archive|$730,08|$1 216.80|$4 867.20|
|Buying new SD-Cards and just keeping them**|-|-|$6 580.00|
|Netflix Standard|$467.64|$779.40|$3 117.60|
|A Starbucks Coffee a day ($2.75)|$3 011.25|$5 018.75|$20 075.00|

\* Mean Time Between Failure means we must replace harddrives every five years to ensure safe storage. I have not included the management cost of this operation.

\** Price based on [SanDisk Extreme 16GB SD-Card from Amazon](https://www.amazon.com/Tarjeta-memoria-Extreme-SanDisk-16GB/dp/B013CP3JDO/). Total of 200 SD Cards at $16.45 a piece. Some will fail over a 20-year period, and they may not even be readable with a modern computer 20 years from now, but including for reference as it is a very inexpensive option management wise - you will not use much time to manage the archiving of your files...



## Conclusion

* Unsafe storage on "harddrives in drawer" is still far cheaper than online options if you can risk the data loss. You __will__ loose data at least once through a career. (Read up on Mean Time Between Failure).
* Cloud storage offers functionality that is a must for a photographer today; you will need at least one basic subscription no matter what.
* Cloud Services are surprisingly much cheaper than Cloud Platforms. Assuming this is economy of scale - most customers will not store close to the limits; therefore the suppliers can live with some outliers storing massive amounts.
* Beware of Cloud Service Terms of Service. TODO: Read carefully and summarize. Know ToS can change almost instantaneously.
* Cloud Platforms are not a viable option unless most of the data can be moved to the Archive layers. I believe this is not viable without specialty software managing the process.

