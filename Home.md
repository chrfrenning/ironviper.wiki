## Introduction
<img src="https://chphno.blob.core.windows.net/ironviper-static/portrait.jpg" height="200" align="right">

Sooo... here we are 👍 It's ~~2020~~ ~~2021~~ 2022 and there is still no obvious solution for professional photographers for storing large photo libraries. Most still rely on hard drives in closets, hopefully with some backup somewhere. Or using cloud-sync file storage services, with few or none photo-specific features. The commercial market is very fragmented, and over the years many have tried and few have succeeded in building viable business models.

For more insight, [read David Coleman's blog on options for photo storage and backup](https://havecamerawilltravel.com/photographer/backing-up-photos-cloud/). It sums up the options very nicely and is up-to-date as of Jan 2020. The recent changes to Google Photos also triggered the conversation again, this time in [the Verge with a "How to choose a photo storage service"](https://www.theverge.com/21561171/photo-storage-service-google-amazon-flickr) article of Nov 2020.

If you are making a living from photography, this is an important decision. And what decision you make have a big impact on how much time you must spend on administrative tasks rather than profit-generating tasks. And service pricing comes in: when you pay for a service month-by-month year-after-year, costs accumulate and make a difference. My conclusion: there is something to be desired. And... the most important question is:

__Who can you trust to store your valuable photos? And how much are you willing to pay? Can the cloud be so easy+convenient it saves you time _and: money?__

My goal with this project is to provide a solution for amateur and professional photographers, at least those with some extra enthusiasm and technical savviness. First and foremost focusing on __keeping costs low__. Using low-cost cloud storage, serverless processing, and __self-hosting__ there is no business model between you and the hyper-scale cloud provider, and __you keep full control of your data__. All open-source, completely free for you to use (apart from the storage and processing costs, that is). And most importantly: all files remain easily accessible should you choose to go another way in the future.

But if there is no business model that works in this domain, why do I do this? I have worked in the digital image and video space since the 1990s and accumulated quite a bit of knowledge over the years. I also work with cloud technology on a daily basis, and the space is moving fast and offering new options. My day job is mostly orchestration of processes and people, so reason one to do this is that I need hobby projects to keep my technical savviness up-to-date. Secondly - and most importantly - I want to share my knowledge with the community. Time to give back, therefore I'll keep journalling through the project to explain the choices I make and why, hopefully that can be useful to someone out there.

Hopefully, this project turns into something that can be valuable to the large community of enthusiasts and professional photographers out there.

__Disclaimer/Spoiler:__ My [analysis of cloud pricing vs on-prem options](./Storage-pricing-analysis) show that cloud storage is not cheap enough to save you money in a 1:1 comparison. However, your time is money too, and the goal of this project is to discover if that convenience, enhanced functionality, and saved time makes up for the price difference - or hopefully gives a real "profit". (I have also written [a piece comparing cloud photo storage services](./Photo-service-comparison) to surface their differences and some of their weaknesses.) When you add in durability and reliability, there is really no match for the cloud.


## User Documentation

If you want to use this system, this section is for you. If you are interested in looking under the hood, so to speak, read the Architectural Documentation and/or the Developer Documentation below.

__Notice:__ The system is not yet mature enough for users. Quite frankly, it doesn't do much yet. If you are not a developer, there is not much this project will do for you at the moment. __However__ I want to hear from you, so please reach out and tell me how you found this project, what you're looking for, and let me learn - this will eventually improve the project.


## Architectural Documentation

If you want to understand how this system works under the hood, read on.

1. [Data Model](Data-Model): The data model is a key concept in a system like this, and there are many considerations and possibly tradeoffs.
1. [Event Model](Event-Model): The application is distributed and decentralize, and individiual components communicate with others through events sent through EventGrid. This document explains the types of events new components can subscribe to.


## Developer Documentation

Do you want to dive into the code or consider contributing to the project? Read the [Developer Documentation](Developer-Documentation) to get stated. 
Or [read about how to contribute](Contributing-to-this-project).


## Keep up-to-date with the project

For the full story on how this project was/is being built, read the [Journal](Journal). To see where it is heading, [read the roadmap](Roadmap). Star this repo to follow updates easily.