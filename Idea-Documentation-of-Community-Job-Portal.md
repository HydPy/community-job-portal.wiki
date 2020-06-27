# Community Job Portal

## Context
In today’s Indian and world IT market, a lot of job openings/positions are filled through referrals and closed group announcements, and the usual job openings are posted on job portals like Naukri, monster and indeed etc. Though the challenge for the recruiter or the manager is to find the right set of people and specific places or groups to look out for people genuinely looking for a change. On the other hand, even if someone finds the right place to post these jobs to such active communities and groups, the job opening information reaches out to only certain setup of people who may be active on the group on that particular moment, so it is possible that someone who is actively looking for change may miss that bit of information. If job openings posted these active groups can be routed to a single platform then such information can be available at a single platform, with that we may solve one part of this hard problem and later in future, if this platform grows then we could work on to solve the first part of the problem as well.

## Purpose of the Project
This project is about creating a community job platform which will be integrated with all active communities through bots on platforms like - “Slack, Telegram, Zulip, Discord etc. Using these bots, community members of such groups can use some predefined text format to post a job directly to the community job portal which can include a trigger for a bot to post the job. Community members would also be able to create their user profiles on this platform. Based on the posted jobs on the platform, our recommendation systems on the platform will directly notify the right person(fit) for the position who is/are looking for a change. A job aspirant can anytime come on the portal to look for the open job positions and apply for it using the given information.

## High-Level Project Modules/Components

### Community Bots with Integration to CJP
* Slack
* Telegram
* Discord
* TBA
* TBA
* TBA
### CJP Web App
Details coming soon
### Job posts through Bots
Details coming soon
### Job Listings
Details coming soon
### Candidate profiles
Details coming soon
### Candidate recommendation engine
Recommendation engine would be responsible to notify the right candidates about the job posted which is matching to their profiles. This engine shall work on data available in the list of job postings and recommend candidates profiles based on some intelligence and then email service or bots shall notify such candidates about the same
### Job Validation Engine 
The idea of a job validation engine is to validate data given in job post and would be the primary service responsible to avoid spam and duplicates.
### Email Microservice - Sending email notification would be a crucial part of CJP, but since this a common use case, so we may look for an already available open-source alternative

CJP ==  Community Job Portal
