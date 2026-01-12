### This page is to serve as an introduction to interested developers to help explain ongoing development projects within TripSit.
> This page is currently a rough draft as of December 23rd 2025. (_Last Updated January 7th 2026_)

* We would greatly benefit from more developers, ranging from UX/UI design to backend server administration. If you are interested in learning more, please reach out on any of the contact methods provided. If you’d like to take up a new project of your own, we would be more than welcome and happy to discuss further. We are always happy to discuss, guide, and share more information!

### Combination Chart
https://github.com/TripSit/drugs
We currently have many new drug interactions and modifications to current drug interactions that need to be added into code. Generally, any additions and or changes to combos.json will need to also be added to drugs.json. This is greatly needed in order to help release the newest version of the combination chart.

In short- to start, visit the GitHub repositories issues section and implement the content to drugs.json/+combos.json, then submit the pull-request for review.
You can see examples of how to do this within the repositories closed pull requests.

We are hoping long-term to improve this system through our database architecture overhaul or script automation. Additionally, we would like a way to automatically check that “duplicated” information through both combos.json and drugs.json is consistent.

### Database Architecture
https://github.com/TripSit/drugs/discussions/20

The [current database architecture](https://github.com/TripSit/drugs) is not ideal. There have been a variety of suggestions and discussions on how to improve the architecture but as of now we do not have any developers able to help work on its development.

The goals for an improved architecture should aim to satisfy a series of things:
Enable applications to pull the database
The tripsit API will utilize this JSON file, so a full API isn't necessary, just a way to download the JSON file to the application.
Allow public users to suggest changes.
A process to review and accept those changes.
A way for the public to review the history of changes.

Wiki does 2, 3, and 4, but without 1, the API won't be able to use the most recent version.
Postgres does 1, but we would need to build something custom for 2, 3, and 4.


GitHub is the only solution that does all four, so we created [this separate repository](https://github.com/TripSit/drugs) to track all changes to the drug information.

In conversations with different developers (namely MoonBear and Pfish), it’s been suggested to have a custom architecture. This may look like:
Move JSON to Postgres
Export the Postgres as a series of CSV
Upload the CSV to github
Modify the Factsheets web page:
Allow users to login with the TripSit auth system
Allow users to modify the page and submit changes
Submission would create a github issue to modify the CSV backend
Modifications to the CSV files would trigger a deployment to postgres
Rest API would be configured to return a JSON-y response after querying the postgres

Mastfissh commented on GitHub in regards to the custom architecture suggestion:
“So, I absolutely love postgres. I've used it professionally for more than a decade. It's the best database technology that currently exists, and it's fantastic at what it does. However, for what you want to do, there are some very significant downsides.

Postgres requires a separate database server. That server takes a significant amount of maintenance (or paying amazon etc to manage it). Synchronizing changes between different postgres server instances (to allow for users to suggest changes, wiki style) can be very challenging. Anyone who wants to tinker with the application will also now need their own postgres server - this is a pretty big obstacle. They will also need to regularly synchronize their DB. None of these are insurmountable problems, but the effort involved is very significant.

If we want the source of truth to be inside git (like the CSV files), I think SQLite might be a better option? It's not as fancy as postgres, but it doesn't require a separate server, so it's much, much easier to work with operationally.”

### Drug Combination Chart Generator
https://github.com/TripSit/drugs/discussions/143

One of our goals is to host a "combo chart generator" on the website that would allow anyone to pick which substances they want to appear in the chart, generate that chart, and then be given a high DPI file that can be printed physically. In order to do this, we need to update and or overhaul our [combination generator code](https://github.com/TripSit/combogen/), which is currently built in python

Currently, we have an interactive [digital version of the chart](https://combo.tripsit.me/), which is built off of our [comboapp repository](https://github.com/TripSit/comboapp).

A previous colleague (Ivan) was able to create a proof of concept going in NextJS: https://github.com/TripSit/combogen/tree/next-js
Matrix
We are interested in setting up and using our own Matrix community. Due to the nature of substance use, some people are uncomfortable using a 'corporate' chat system like Discord, and we would like to extend our reach to more people. To do this, we would need our moderation tools to work across Discord to Matrix so that our moderation team can have a unified experience.

### TripBot
https://github.com/TripSit/TripBot

Our Discord bot is in over 500 Discord communities, and we aim to make it an awesome general utility bot with an emphasis on harm reduction. By being in so many guilds besides for our [own](https://discord.gg/tripsit), we can hope to reach thousands of more people than we would just by ourselves. It also includes our tripsitting system so that any other community can set up and manage their own tripsitting system. Kind of like franchising but with much less control - we give you the backbone and you take it from there. 

TripBot is a years-old project with a mixture of professional and amateur coding. It can always use package updates, updates to old functionality, and new functionality. Our bot is built on node.js and 99% of our codebase is typescript/javascript, knowledge of these is necessary to help with this project. 

We are also interested in connecting our instance of TripBot to Telegram, WhatsApp, and other services.
TripSit Learn (Moodle)
https://learn.tripsit.me/

We have our own online learning platform where we host our "Intro to TripSitting" course - a prerequisite for anyone who wants to be a tripsitter on our server. This is a full college-level learning platform where we can invite new students to take up courses. We can add teachers, editors, reviewers, basically, how a real college would work.  

We would be happy to host additional courses on various harm reduction topics. The ideal is to have many different courses such as tripsitting, advanced moderation, EMS contacting, etc, and be able to see when a user has taken these courses on any server that has TripBot.

### Website
Our website is built on next.js and 99% of our codebase is typescript/javascript, knowledge of these is necessary to help with this project. The website can benefit from modernization, updates, and other various improvements. We also have various side projects like the combination chart that we would like to streamline into the website.

We want to move the rest of our websites, such as our different tools, all under the same next.js framework so everything is visually the same and in the same project. Currently it’s fairly scattered among different repositories. They are all dockerized, but some of them are written in PHP and converted to ts/tsx to use on the website.

Additional website projects include a need for a [feedback form](https://github.com/TripSit/website/issues/196), improvements to our [digital website generator](https://github.com/TripSit/website/issues/197) to allow for sources, [nicknames](https://github.com/TripSit/website/issues/197), translations, and a way to [archive cited trip reports](https://github.com/TripSit/website/issues/198).
***
> You can see this document's mirrored page on our [Research Document](https://docs.google.com/document/d/1cT4wONr4GsijbzeYPAFpSpZh0Mq5u7SEQkTHbxDxAVA/edit?tab=t.y19lvao32dzj).