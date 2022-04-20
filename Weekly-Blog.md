_A weekly blog about my progress, my project, or something interesting I learned related to open source during my class explorations_

## 04/18/2022
As a group, we have decided to move from using SQLite to Firebase to house the database for our project. It was my job this week to learn about Firebase and create a database (which I have done successfully). We plan to integrate the database into our project in the near future (Firebase is designed to allow for easy integration with JavaScript apps) but for now just the database itself is set up and ready for data/users to be added.

## 04/11/2022
This week I worked on documentation for our project database. I created a data model with tables that would be included in the database and descriptions of each of the tables' functions.

Unrelated to the project, but related to class: In an interview this week I was asked about CI, and thanks to the lecture and lab we had on CI/CD I was able to discuss this topic well with the interviewer. Hooray for learning!

## 04/04/2022
The popular NPM package, _node-ipc_, has recently been updated to protest Russia's invasion of Ukraine (a summary of this can be found [here](https://thehackernews.com/2022/03/popular-npm-package-updated-to-wipe.html)). With these alterations, users with IP addresses in Russia or Belarus were targeted and the contents of arbitrary files were wiped. 

This instance of "protestware" brings up two main concerns: 

**1. how do the dependencies in your code affect its security?**
    
It is clear from this situation that dependencies are not guaranteed to be secure. When incorporating dependencies into your project, it is important to weigh the benefits against the potential risks of using the dependency. If a breach in your code's security could majorly impact the project, or others' personal/sensitive information could be compromised, etc., it might be smarter to decide against using dependencies.

**2. is open source the right place to be protesting?**
    
Using open source code as a means to protest could potentially undermine the trust between users and developers. It goes without saying that what's happening in Ukraine is extremely serious and this war should not continue, but introducing malicious code into an open source project to make a statement has the potential to harm users (in this case, not just those in Russia or Belarus too). The fact that a nation is leading a war does not mean that every citizen of that nation aligns with these goals/ideologies. Any of these individuals that attempt to utilize the _node-ipc_ library in their code are being punished for something they personally didn't do, and also cannot control. 

Furthermore, what about users outside of Russia or Belarus who use IP-spoofing (for non-illegal/non-malicious purposes)? If their spoofed IP address seems to point to either of these target areas, they could be mistakenly attacked by this modification to _node-ipc_. 

Open source projects cannot succeed without trust existing between the users and the developers. When a developer decides to implement "protestware", it jeopardizes this trust, and therefore the success of the project is jeopardized as well.

## 03/28/2022
I have been assigned to research and document the type of database tables to be used in our project. Since we plan to use SQLite for the project, I have begun some research on SQLite to familiarize myself with it. I am also working on documentation for the tables and how they will be linked.

## 03/21/2022
I have added some issues to the project repository, as well as incorporating our milestones from the project proposal so that we can assign issues to a specific milestone as we continue to work on the project. I also committed the Code of Conduct that the group will be using - the Contributor Covenant. 

## 03/14/2022
We have prepared for our interim report and the team is working on items like the community guidelines and README for the repository. We are also discussing the roles each group member will have within the project.

## 03/07/2022
I have started to familiarize myself with React since I haven't used it before. I have watched some tutorials and read through some resources so that I can begin contributing to the project in the near future.

## 02/28/2022

Since last week, we have done some research surrounding what databases would be best to use alongside React. The group has decided to use MongoDB as well as SQLite. 

## 02/21/2022

I'm excited to begin working on our group project, [RoomMate](https://github.com/abagramian/RoomMate). We have decided to use the React Javascript library in our project. Additionally, we have come up with a semester plan as well as milestones we will aim to achieve throughout the remaining weeks.