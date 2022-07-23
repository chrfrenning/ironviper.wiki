This journal is in reverse chronological order. For the full story, go to the bottom and read the section by section upwards.

## 23 July 2022
Things are spinning and working again - and I've landed on React+Typescript for the frontend and DotNet for the API. I've chosen Material Design for the user interface, this should be familiar for you Android users out there. The UI components are from mui.com. We're at the point where folder structure is shown, files are shown in a very ugly thumbnail grid, and you can drag'n'drop files into the grid to uload them (yes, the converter is also back in shape now).

BTW: Getting rid of a full year or so of software rot was ugly, so I am now working in the scratchpad branch. I will create a big PR into main once this is ready to be installed and actually used by someone and squash merge my ugly git commit history.

This is fun!

## 12 July 2022
Implementing a new system for folders that can also serve other tree structures in the future. I place each tree in the forest, literally, the `forest` table. Files will be leaves in the, yes correct!, the `leaves` table. This is in place in the dotnet api scaffold, and used a long hour to implement this in python too today so the converter can use it. I do not want to make the converter dependent upon the api, and now regret that I have python in the converter as that forces me to duplicate implementations like this. But I won't prioritize rewriting the converter at this time; it is way more important to get to a PoC stage.

## 11 July 2022 (eve)
Yes, software rot and vermin removed from the code base. Weird how half-finished work combined with two years of upgrades to just about every tool and framework just causes a seemingly infinite list of todo's. Now this stuff is working again, and I've also added a number of insignificant improvements. Important thing is that this is now a base I can continue working from.

One big surprise has been limitations to Cognitive Services. Really great initiatives on Responsible AI and the requirement to sign formal contracts (or even apply for permission to use certain features) means automatic deployment is no longer possible, which is a significant setback to my plans. Will require some research to figure out how to go about this. I was planning to build in face recognition, as organizing and searching by people is very useful - I may have to reconsider that now.

Next step now is to build a solid structure around folders and files, and a basic UI that allows drag'n'drop uploads through a web browser.

## 11 July 2022
This has been one intense weekend of work - there was almost two full years of software rot that had to be cleaned up to kick some life into this project again. I haven't touched this in 17 months according to Git, and things have changed a bit. setup.sh is working again; the converter is compiling with Python3 and I'm introducing an API using DotNet Core and the Minimal API framework. I've also started building the UI using React. Lets see where the next weeks and months take this. Goal just now is to wire it all up and ensure smooth uploads through the browser and features to maintain a folder structure.

## 14 Feb 2021

Wow, what an autumn it has been. WFH and Lockdowns in combination with a tough workload at my dayjob stalled this project. It feels good to be back looking at the code and figuring out the next steps, but no news yet. I have a half-completed events model in place, but can't remember if it works or is broken, so making my goal this eve to figure that out, and see if the code can be merged. The goal with the event model is to make sure file conversion starts immediately after upload, even after long times of idleness, and that scale-out is as quick as possible if/when massive file uploads/ingestions are started.

Also, this project obviously is not catching _any_ attention. If you are out there, let me know in the new Discussions feature here at GitHub. Just say Hi and how you came across this thing. OK?


## 8 Aug 2020

Nothing changed in source code this week, but that does not mean I have not been working. I started out by reading stories about open source projects and startups in this space, and, well... the news was not very promising. So many have failed at this over the years. So before just coding on, I thought it was time to revisit some of my assumptions and make sure I am moving ahead on the right track. After all, I will easily spend a year or two on coding this just to get to a decent MVP (knowing very much of my time is spent on my day job and family), so better get it right at first try.

If you've read this journal so far, you will most likely enjoy my two draft articles from this week:

* [Photo service comparison](./Photo-service-comparison)
* [Storage pricing analysis](./Storage-pricing-analysis)

They are not complete by any means, but I have gathered what I believe are the most important aspects of the photo services of 2020. I will continue updating them as my initial thoughts and reactions mature.

One project I was especially sad to see die is [Trovebox](https://en.wikipedia.org/wiki/Trovebox) which is also [hosted here on GitHub](https://github.com/photo). It had many of the same thoughts as I have had in making this project (open-source, self-hosted), but got lost on the way and is no longer actively maintained. Given the time gone since the flame died, I haven't reached out to any of the funders, but if any of you that read this have insider information, I'd love to have a chat.

Another [project that is actually promising is Piwigo](https://piwigo.org/). They have an open-source, self-hosted version and also a commercial SaaS service with same software. I have not tested Piwigo myself, and making that one of my next to-do's.

- [x] Test SaaS version of Piwigo (no support for RAW files)
- [x] Install and test self-hosted Piwigo with aim of OSS contributions or fork

If you read my conclusions on storage pricing, you will hopefully understand and agree with the following: for ironviper to become a success, we need to leverage the price levels available through archive storage. Therefore, **one of the basic requirements of this project must be to have an approach to hierarchical storage management that fits a photographers workflow.**

With that in place, this solution can compete with cloud services such as Dropbox and Google Drive in terms of price, and beat them in terms of SLA (the SLAs backing cloud platforms far outperform those of the typical cloud services).

Also, this gives ironviper a clear unique selling point: it must excel at managing hierarchical storage. This is not something you can build easily on top of an existing application; it must be built in from the ground up - both at the architecture and user experience levels.

My conclusion is that the audience for this project has narrowed somewhat with this new knowledge. The user group must now be defined as:

> **Target audience:** Professional or enthusiast photographers with RAW collections of more than 20TB with the need of a professional-level SLA backing their storage and sufficient technical savviness to self-host a solution in Azure

This is certainly narrowing the addressable market significantly, which can be one of the reasons why many companies have failed in this pursuit - it is hard to get the funding necessary to build a company if your addressable market is too small. (Given the assumption that the consumer market is in the hands of the giants, a battle that can no longer be won.)

But hey, my intention with this project was not to build a viable business, it was to have fun, keep my tech skills up to date, hopefully teach the community something, and (again hopefully) build something of value to a group I really enjoy working with.

## 2 Aug 2020

Investing another hour in the dark magick and finding optimal ways of using ImageMagick.

While doing so, two random thoughts came up that I believe belong here in the journal:
1. Smartphones are now our primary interfaces. They are portrait by default. This affects the photos people take, and also how we view and browse. I need to optimize for this experience when creating the grid and choosing thumbnail sizes.
2. A classic desktop preview page is hard to design well for both portrait *and* landscape pictures, as they require different parts of the screen. When allocating a square for the image to live in, we end up with smaller photos than our screens would allow. Must investigate layout options that are optimized for the two, and see how that works out UX wise.

## 1 Aug 2020

Saturday, and the Swiss National Day! Today we'll celebrate with a bonfire (late evening as it doesn't get dark here in Norway this time of year). Before that, trying to spend some minutes on progressing this project.

#### Dark magick
Attempting to finalize the flow-grid, got stuck in some imagemagick, well, ehhh, dark magic? I'm guessing -auto-rotate is performed quite late in the processing pipeline, so my resizing dimensions were screwed up when processing portrait images from digital cameras.

Also discovered ImageMagick by default writes JPEG. So far we've been double-compressing our renditions, which leads to quality loss. Now using the PPM format for the temporary in memory copy, which should both be faster and preserve quality better. There may be a memory hit from this, need to investigate this.

- [ ] Check imagemagick memory usage during thumbnail creation

#### What's a thumbnail, anyway?
Just realized I carry 20 years of history with me when I selected the initial thumbnail and preview sizes. Gotta remember that an iPhone now has ~2500 pixels now, so we won't get very far with 200 pixels and that stuff... If we want to properly represent images, we need serious amounts of data!

So why create small thumbnails? I do believe there is a reason for the smallest sizes still, and have a trump card up the sleeve that I will soon try in order to create an ultra-fast grid. This is one of the most important UX aspects of a photo library (ie how fast can you browse to *that one* photo you're looking for).

1. Clients, especially phones, often have limited bandwidth - think 4G or worse, hotel wifi
2. Egress bandwidth is a cost driver, so if you have millions of users, even thumbnails will add up and drive cost

However, previews need to be high quality, and I've now corrected the rendition function to also create a version suitable for iPhone Xs Max.

__Status:__ Nothing changed in the source, just theory this day.

## 31 July 2020

Finally Friday! And weather is great here in Norway, so time to clean up the terrace after weeks of rain. Weekend plan: work on this project from the cool of my garage, with intermittent pauses in the sun and two good mountain bike rides in the vicinity.

Task for myself: Post a picture of the garage and working environment for this project! ☑️ 

__Status:__ Scaffoldes python library for common code, converter is getting to the point where it needs to be refactored for readability, extensibility and testability. Sending NewFile and NewFolder events through eventgrid.

__Story:__ Didn't see that left hook coming... Turns out Docker cannot include files outside the directory of the Dockerfile, so my Python library thought does not work. Need to figure out best way forward, here's current options, none validated yet:

1. A formal build step for the container, i.e. copy all required components to ./build/container and then build
2. Ignore at the moment and reuse code by copy-paste methodology (fastest)
3. Rethink the python lib and python code structure
4. Move Dockerfile to the root of the project

Off to a bike ride and then some coffee before I try to figure this one out.

#### The startup garage

Every new project needs a garage to start in, right? True for this project too... Nice way to switch between day work and moonlighting project, plus during the summer holiday it has been a nice escape on warm days.

<img src="https://chphno.blob.core.windows.net/ironviper-static/the-garage.jpg" width="400">

The whole social-distancing and working from home deal with Covid has definitely affected the garage. Can you find?

1. My outdoor activity?
1. Caffeine dispenser(s?) for long night shifts?
1. Electronics projects?
1. My gym?
1. Coding station?
1. TV for learning more German?
1. Sound for getting into the coding zone?
1. Very infrequently used painting zone?
1. My sons favorite soccer club?

## 30 July 2020

__Status:__ Forgot journaling for a few days. Been working a bit offline, time to bring this into the project. Main page is updated with prototype "Flow" layout. Think this will be preferred by many. Done stabilizing stuff, and prepped for extensibility. Creating cognitive services and eventgrid.

## 24 July 2020

__Status:__ Split api and website for easier debugging, static website now contains url of api in /js/client-library.js (created during setup.sh). cors added, if --development specified will also include localhost:5500. New params to setup.sh --noclone (use current branch) and --development (for first time use, prep for dev work). Not much functionality, but what is there now works!

__Story:__ PoC, MVP, or Agile? Well... I have made a lot of assumptions so far, and I am still challenged on details. My goal now is to provide a Proof of Concept - and determine to which extent I can build this system on the very basic services of Azure. What will the tradeoffs be? I really wanted to run everything through Functions and Proxies, but development turned out to be too hard. Will revisit this once I am in a more stable state, may be able to have one dev and one prod version once we're running with a proper clientside framework.

What's the difference between a PoC and an MVP? As I see it, a PoC is the shortest way to a point where you prove if you can use a set of tools/technology to solve a task. The code will not be perfect, may not contain tests or proper error handling. Stuff may not make sense (or even be usable in the real world).

An MVP on the other hand, should be coded well and on a stable platform, with the goal of providing a product that is useable. In other words, it should start up properly, keep running even under unexpected circumstances, but offer only the very minimum of features needed to give "business value".

So here's the plan for this project:

1. Create a PoC for an azure based, low cost, self-hosted raw-photo storage for enthusiast and professional photographers
1. Test the market for interest in such solution. All my market research so far shows this is still an unsolved problem. The leaders in the market only support JPEG (!) and focus on presentation and sales of your images, not tools that help with your workflow or daily tasks (hey: give me feedback if you believe I'm wrong).
1. Figure out which features photographers want and need to make this system a big step up from generic services such as Dropbox, Onedrive, et al.
1. Test assumption of self-hosting. Is this viable for a large number of users? Enough to make this worth the effort? Can an Open Source project with no marketing reach far enough? Or is a SaaS-like model necessary to get a large user base? (There is such a long list of companies that have failed at this, and keep failing, most notably Flickr that never really turns out as profitable.)
1. If I can solve the above (meaning there is 1) interest, there is 2) value to provide), how can I make sure this project can live on safely? Enough OSS enthusiasts to build a strong enough community? Donations? Much coffee?
1. And finally, a guiding light: design the project from the bottom up so that if the project itself fails, users can continue using it in the current state and always access and use their files using generic and freely available, generic tools.

## 24 July 2020

__Status:__ Uploader maintains folder structure (same representation on blob store). Ingestion picks up path info and maintains folder structures, raw scaffold. Command line args for upload.py (use -h for instructions)

## 11 July 2020

__Status:__ Just some small updates; uploader now writes original filename and modified time as metadata on the blob. Plus calculates checksums client side. Improvements to front end, detail view is scaffolded.

## 6 July 2020

__Status:__ Had to pause a bit, busy summer vacay :) I considered Logic Apps for auto-scaling of the containers, but being a programmer, found it easier to control this the way I wanted in code. Changed to Azure Functions, in place now but not tested for real.

__Story:__ Startup and scaleout (up to 10 instances created by setup.sh) is handled by an Azure Function that runs every 15 seconds. This means it runs ~172.000 times in a month (still within the 1M free tier on Azure :). Most users won't ingest that many files a month, so it will be cheaper to just react to event notifications when a new file is ingested and make sure we have enough running containers then. But that optimization will have to wait for later; need to focus on some actual functionality now.

10 instances maximum? This should be sufficient for most users. With an average ingestion time of 4 seconds for a digital camera negative (RAW file), you will be able to ingest about 1500 files in less than 10 minutes. This means the converter will most likely keep up well with your upload speed due to bandwidth restrictions (on your side, not cloud side ;) ) If you are ingesting smaller files, much more than that. Want more speed you say? Simply create more containers using the same naming convention, and the scaleout script will automatically start them when needed. You can copy the code from setup.sh. (Idea: Create a python script to make this easier.)

## 1 July 2020

__Status:__ Experiments on container scaling. New ./tools/scaleout.py for manually scaling out with one node.

__Story:__ When new files are ingested into the system, we must ensure there is enough converters running to ingest the files quickly. A normal digital camera file now takes about 4 seconds to process, which means we can handle ~15 files per minute per container instance. I think I will go for a solution where the UI triggers a pre-start, container 0 (the first/default container) is ensured to be running when a new file hits the storage (safety mechanism as not all uploads will start in the UI) and further scaleout is handled by a timer-based function that will scale out if there is many files in the queue. It will check the queue length every minute, and add one container on each run if there is more than 15 files in the queue. Come to think of it, maybe the a single function can take care of all of this? Have to leave it here for now, will come back to this.


## 30 June 2020

__Status:__ Still some stuff missing, but almost building, deploying and DOING something now... give me a few more hours... UX enhancements to setup.sh script. New update.sh script for those wanting to customize. Scaffold for converter container auto-scaling. Bug fixes. Discovered I can't do docker build in Azure Shell, using cloud build instead; that was a quick fix. Concluded on frontend framework, will reveal what and why later. #staytuned

__Story:__ Not the most productive day, had an intense day at work and not much energy over. But I think I have done some nice improvements and bug fixes to move the project further ahead to a very early version that at least builds and deploys automatically. Why spend so much time on the scaffolding and build/deploy experience at this time? Well, experience has taught me that this will save a ton of time later in the project. Automated builds and deploys is not only making a product useable for just about anyone, but also helping developers, especially when we come to the point where we both want to add functionality and fixes bugs at the same time. Also, these things have a tendency to be pushed further and further into the future, or never tested properly. Having it in place early and testing continously makes sure the product is always available for anyone to test - which means we can share ideas, thoughts, plans and help make it better together! #iloveopensource

🌴 Also, holiday is coming up, and with lockdown and stuff I will have much more time to work on this project over the next few weeks. Looking forward to it!


## 29 June 2020

__Status:__ Building and deploying container to Azure Container Registry. Spinning up a so-called primary conversion instance, this will be the one that is always readily available. Note: this container does not stop atm. This means you have to manually stop it to avoid the costs of keeping it running.

__Story:__ Discovered that container registry cost ~$5 per month. So, in thinking of operational cost, this equals the storage cost of about 300GB of files. And given that most users of this will run with one of the release versions, this is unnecessary cost. I will leave it as is for now, but once the project stabilizes I will push the main branch releases to Docker Hub and use that image instead to cut cost. Those interested in full control or customizing the project can run setup.sh with '--development' flag to deploy a custom image via Azure Container Instances. But that is a to-do for later.

As ingestion is a relatively seldom task for most users of a system like this, I want the conversion containers to shut down when not in use. A container instance in Azure typically starts in <45 seconds, so we can tolerate that the first file takes a bit longer to ingest (and there are ways to optimize for this too, e.g. by triggering a start when a user makes an intent towards ingestion). I am testing to build this into the container itself - if no files have been detected for 10 minutes, the container will shut down. To start it up again, I'm considering a time-triggered Azure function that checks the ingestion queue every minute and fires up the container if files are pending.

## 28 June 2020

__Status:__ Been researching how to calculate hamming distance on perceptual hashes on very large datasets. Implemented basic handling of generic (unknown) file types; for now the system handles only jpegs. Deployment now works, fixed a few bugs. Still no working app, but we're getting closer. Working on a PoC for the frontend, so that we can show results. Next step is the converter container. Considering a big mug of coffee and an all-nighter to seal the deal... Well, at least got the frontend working.

Discovered that the JSON returned from the Azure Table Storage service is a bit cumbersome to work with. It would be ideal to just dump it directly, less processing on the server that way. But I would like something that is nicer to code with on the client side. That also gives a huge future benefit, as the data format is then abstracted from the source, both hiding the real source and possibly making it easier to change datasource in the future.

__Story:__ File types - we need to handle RAW and almost all image file types. This is quite boilerplate work, so at this time in the project I will focus on getting the scaffold to a place where all components work together before going down the (quite tedious) path of supporting all file types.

_Interesting topic though:_ Dedupe is an important function, but quite compute intense in both calculating the hashes but specifically finding duplicates. Hamming Distance is the way to go for visual matching. There are other heuristics we can use as well, such as file hash (completely identical files, more common than you think), metadata id's and I believe also camera exif information on make, lens, datetime can be useful. Most are easy to implement, but calculating hamming distance is expensive, and especially challenging with the primitive services I've chosen so far. Thinking of this now as it may have impact on system architecture.

## 27 June 2020
__Status:__ Added some sample files and ingest them when setup is done to test the system. Fixed a couple configuration loading bugs. Reversed the order of this journal. Restarting frontend and API scaffolding. Is python a better language for the API than javascript? #thoughts Working on deciding infrastructure for the frontend and API.

__Story:__ Do static web hosting from azure storage accounts support routes? Nope, it doesn't. ❌ Can we switch to app service? Well, the free plan does not scale out. This means a site with varying usage (e.g. a very busy month vs many very silent months) accumulate fixed cost. ❌ And the new, in-preview static web app service would be ideal, but requires a github repository we can write to. #notideal The solution for the API and Website seems to be the Azure Functions Consumption Plan + Proxies + Storage Account Static Web Hosting. ✔️ This means we can also use other triggers for the API functions, such as timers and events, which will help us with system maintenance (and I think also a requirement for scaling the conversion containers). Happy with this 😸 

Should we use and deploy a CDN right away? Definitely beneficial to have this from the start for testing purposes, that way it will be integrated and tested all through the development process. On the other side, it is easy to add a CDN later, and most users won't need one. For now, I leave out the added complexity, also because it will add to the runtime cost of the solution. Keeping to the goal of keeping costs as low as possible.

First working session of the day: Completed creation and deployment of static website, the function and a working GetVersion function call. Next step is proxying the static website and adding routes to expose file information through the api.

Note to self: Fun to run 'sudo docker run --rm -v $(pwd):/code khor/git-hours' in the repo. This gives a _very conservative_ estimate of number of hours spent on this project. 🕙 


## 26 June 2020
__Status:__ This keeps puzzling me: __WHERE__ do photographers store their files today? Dropbox? Onedrive? S3? Flickr? Harddrives?

__Story:__ In many parts of the world, uploading to the internet is slow. That means it doesn't work as a part of the primary, sequential workflow of a busy photographer. Dropbox and the other syncing tools have more or less solved this. Place your files somewhere (straight from the SD-Card), and the upload happens in the background over hours (or days!). So the next question puzzling me is: How important is integration with services like this?


## 25 June 2020
__Status:__ I am writing this one day early, since it is so late in the day. I wanted to use Azure Static WebApps for this project. Easy and cool, global distribution with failover, support for Javascript serverless functions. However, that does not fly. Changing to hosting straight from the storage account and a separate serverless functions app. Read the Story for details.

__Story:__ Azure Static WebApps requires a GitHub repository to deploy from. I want ironviper to deploy nicely and automatically also for non-developers. A requirement is that the user can execute a single command line from the [Azure Shell](https://shell.azure.com/) to setup the entire system in their Azure tenant. Azure Static WebApps require GitHub actions to work, and that would force a user to fork the branch. I don't see this as a viable option, and will change route to use static web hosting directly from the storage account and a separate Azure Functions backend on the consumption plan. This will keep cost to 0 when no traffic (apart from the storage required to store the files themselves).

Note to self: If you choose .NET Core for the API, you can deploy that in a container on any cloud. Could still run on the Free plan in Azure Web App. However atm I consider Functions on the Consumption plan a better option as it will scale indefinitely without any deliberate action from the admin.


## 24 June 2020
__Status:__ The converter is containerized and ready to go, but with support for basic file formats only. Read: it does not support RAW files. It does not support other color-spaces than RGB. It does not support other file types than JPEG 👎 . It will improve in the future.

__Story:__ I discovered that the Python docker images are fairly big. My little converter that uses built-in ImageMagick and python comes out at a whopping 900+ Megabytes. I would like to see a smaller container, given that we will be scaling them up and down pretty quickly as files are ingested. I might have to port the converter code to another language to get the container smaller. GoLang could be an option, or Javascript on Node.JS. However, that is not important at the moment, much more important to focus on features. So putting this in the drawer for now.


## 22 June 2020
__Status:__ Quite some days of work has gone into this, and it is far from something others can use yet. (I started this work about a year ago, but have had little time to pull all the pieces together.) Individual components work and form a basic system. It is possible to deploy needed infrastructure in Azure, and if you can manually ingest files and run the container image, you will have a system that detects newly ingested files, picks them up, creates thumbnails and previews, and extracts exif and xmp metadata. Nothing to show what has happened though - no app, no website.

__Story:__ I'm designing ironviper for running on Azure. The reason is that I know Azure in-depth, so I can move faster than on other cloud platforms. Also, the free offer is quite generous which allows you to run a test with no real cost, and the Azure Shell is a great experience for installing the software. After all, this project turns into more of an old-school "download, install, and run" software experience than a modern-world software as a service. The world has changed quite a bit lately, so it will be awesome anyway! 😸 

I have not considered multi-cloud at this time. The tech available for running seamlessly across clouds will have higher runtime costs than services I can choose now that I'm thinking Azure only. Who knows, things may change in the future, or someone may chip in and help me port. This is OSS after all. 

Programming-language wise I am keeping to dynamic languages, python for the (very) back-end, javascript (frontend and API) and shell scripts (for deployment). Let's see how far this takes me.