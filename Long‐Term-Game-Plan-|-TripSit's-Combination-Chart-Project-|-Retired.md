## This document is retired as of January 12th, 2026. This page is to serve as an archive for the document.

TripSit.me Combination Chart Project | Long-Term Game Plan

Main Research/Content-Related Updates
Drugs to be added to the combination chart:
Pregabalin
Diphenydramine (DPH)
4-Methylmethcathinone (4-MMC/Mephedrone)
Lithium

Meta classifications rework
Meta classifications are currently grouped into categories.
The goal is to shift into using singular drugs for classifications.
Various ways are being discussed on how to best implement this.

Developmental Projects
Migrate JSON data to a relational database
Update website to a manageable codebase and utilize newer NextJS feature sets.


This is a list of all GitHub posts that discuss meta content and what content they discuss:

Content & Research:
The majority of our content resources is going towards updating the drug combination chart. To learn more about this work and how you may be able to contribute, please see our [research document](https://docs.google.com/document/d/1cT4wONr4GsijbzeYPAFpSpZh0Mq5u7SEQkTHbxDxAVA/edit?usp=sharing).

We do have active development based on contributors to our [factsheets](https://tripsit.me/factsheets) and [other tools](https://tripsit.me/#resources), and these too are open to contributions anytime.

Please feel free to reach out through any of our [contact methods](https://docs.google.com/document/d/1cT4wONr4GsijbzeYPAFpSpZh0Mq5u7SEQkTHbxDxAVA/edit?tab=t.h2z8wajxu522) for questions, comments, and further information.

[GitHub Pull Request #128](https://github.com/TripSit/drugs/pull/128)
[GitHub Issues #45](https://github.com/TripSit/drugs/issues/45)
[GitHub Discussion #16](https://github.com/TripSit/drugs/discussions/16)
Switching the database to use chemical names (e.g., Lysergic acid diethylamide instead of LSD).

[GitHub Pull Request #127](https://github.com/TripSit/drugs/pull/127)
[GitHub Discussion #16](https://github.com/TripSit/drugs/discussions/16)
Shifting from drug categories (e.g., opioids) and wildcard drugs (e.g., 2C-X) to individual classifications. The posts also discuss identifying and categorizing MAOIs within the database and distinguishing NBOH from NBOMe. Additionally, we need to determine if interactions for one drug (e.g., Amphetamines) can be applied to similar stimulants in the database or if each interaction should be reviewed manually.

[GitHub Issues #350](https://github.com/TripSit/drugs/issues/350)
4-methylmethcathinone classification

[GitHub Discussion #358](https://github.com/TripSit/drugs/discussions/358)
Translations and slang terms for the combination chart.

[GitHub Discussion #198](https://github.com/TripSit/drugs/discussions/198)
During my review of the database drugs.json, I took a series of notes throughout. These range from things I'd like to go back on to more meta conversations. I'm transferring my notes here in order to keep with our goal of shared information and access. Please feel free to read and respond to any of it. My plan is, as time allows, to go through all of these and create proper posts/edits for them. The notes are not organized as of now, nor edited at all, and are largely here for myself to go back to.

As an additional note for clarification, drugs.json is our drugs database (separate to our combination chart, which is in combos.json for the current moment), and is a large 35,000+ text file that contains a wealth of information on different drugs. The hope is to review, update, and add to this database. This can be from someone suggesting a drug that we do not have in our [database](https://github.com/TripSit/drugs/blob/main/drugs.json)/[factsheets](https://tripsit.me/factsheets), to someone updating dosing information we have for a specific drug.

Graphics:
[GitHub Discussion #371](https://github.com/TripSit/drugs/discussions/371)
[GitHub Discussion #162](https://github.com/TripSit/drugs/discussions/162)
There are a series of graphic overhaul changes that are on-going for the combination chart.
These include reordering the drug list, revising the disclaimer, reviewing combination symbols, and updating QR codes.

Development:
[GitHub Discussion #20](https://github.com/TripSit/drugs/discussions/20)
Overall database architecture

[GitHub Discussion #143](https://github.com/TripSit/drugs/discussions/143)
Dynamic combination chart. One of our ultimate goals for the future is to create an interface for the combo chart that allows people to select whichever drugs they want, and they can receive a TripSit-branded chart that they can print out and display.

[GitHub Discussion #32](https://github.com/TripSit/drugs/discussions/32)
Source field discussion

[GitHub Issue #196](https://github.com/TripSit/website/issues/196)
Form Request for Drug Combination Chart Feedback Form

[GitHub Issue #197](https://github.com/TripSit/website/issues/197)
Currently the digital combination chart ([https://combo.tripsit.me/)](https://combo.tripsit.me/) has a singular drug name/drug class for each substance option. If possible, I'd like it if we could have a footnote that lists the different nicknames for each drug (nicknames should be able to be pulled from drugs.json). Perhaps with a drop down or when a combination is selected?

[GitHub Issue #198](https://github.com/TripSit/website/issues/198)
Some combinations for upcoming drug combination chart additions cite experience reports ranging from Erowid to Reddit. It may be worthwhile to see if we can (with permission if relevant) archive the trip reports we cite in order to ensure their longevity. If we are able to create a way to host this ourselves and have a function to easily add these reports to the archive, that would be great.
***
> You can see this document's mirrored page here: [Long-Term Game Plan](https://docs.google.com/document/d/1oEl-ZvfECPmadBxXbwIkP6kOUYJyf01DqBTxvP8O0Iw/edit?usp=sharing)