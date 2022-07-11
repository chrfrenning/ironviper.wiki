I'll try and explain my roadmap for this project.

I am making a lot of educated guesses on this project. The first goal is to qualify and disqualify these assumptions, with the main goal of seeing if this project has a place in the world (meaning: it will provide value to users).

* Assumption #1: Photographers capturing RAW and with libraries larger than 1TB have no really good options for long-term secure data storage. 'Many' photographers already store their files in Azure or Amazon using generic tools.
* Assumption #2: A self-hosted cloud storage solution will offer (substantial?) cost savings over other solutions.
* Assumption #3: An Open Source solution can be easy enough to deploy and manage to work for users without development expertise
* Assumption #4: There are enough photographers with libraries larger than 1TB looking for a solution to make this worth doing

In running this project, I will have milestones with Goals to complete (me) and Gates to proceed. If I cannot prove the conditions of the Gate, the project will have to pivot or be stopped.

## Milestone 1: Proof of Concept (PoC)

__Goal:__ Proving that using only "primitive" cloud services (in this case Azure Storage blob, tables, queues) and blob-tiering (hot, cool, archive) we can provide a solution with sufficient value and significant cost-saving over comparable alternatives, including support for RAW files. Prove Assumption #2 and #3.

__Gate:__ Start personally inviting industry experts and select photographers to test the solution for feedback. Prove Assumption #1 and #4. Gather knowledge for MVP requirements. Determine what is the minimum number of regular users required for project to be viable (see X in Milestone 2 Gate).

Details of this phase are managed in [this project board](https://github.com/chrfrenning/ironviper/projects/1).

## Milestone 2: Minimum Viable Product (MVP)

__Goal:__ Stabilize the code base and features enough to be production quality. Build an onboarding and deployment process that works for users with no development experience. Make UX attractive. Enough features to provide value for a professional photographer (don't know what these are yet, see Gate for Milestone 1).

__Gate 1:__ Get X number of professional photographers to deploy and use the solution on a regular basis (figure out how to measure this).
__Gate 2:__ The project has enough interest to attract at least Y other active contributors. This is necessary to ensure survival should I be hindered to work on the project for a while or permanently. Determine what Y is in the process, guessing 3 at the moment.

Details of this phase are managed in [this project board](https://github.com/chrfrenning/ironviper/projects/2).

## Milestone 3: v1 Completed Project

__Goal:__ Project has enough features to provide substantial value to users. Optimized for performance and usability. The code is refactored and tidy to the extent that contribution to the OSS project and customization is easy. The project is well documented.

__Gate:__ A community is established around the project that is strong enough to support users and ensure network effects and widespread adoption.

Details of this phase are managed in [this project board](https://github.com/chrfrenning/ironviper/projects/3).

## Future milestones: vNext's

It is too early to say what the goal for vNexts will be - there is so much to learn before we get there! But it is not too early to [gather ideas in this project board](https://github.com/chrfrenning/ironviper/projects/5).