## SBU Projects 2015 - 2016 Reference ##
### SIL-A: Realtime Dictionary ###
Product Owner: Cambell Prince

* The Flowdock [flow](https://www.flowdock.com/app/palaso/real-time-dictionary)
* The [Trello board](https://trello.com/b/xb6QKMie/realtime-dictionary)
* The Github [repository](https://github.com/sil-student-projects/realtimelexicon)

Primary repository branches.  See also the Github workflow below.

* Primary development branch `master`
* Live branch `live`

[Weekly plans](https://docs.google.com/document/d/1pssalEkgqm2YiFagVFK9EbtjmeZCXseFYGunyyCvMHQ/edit?usp=sharing)

[Sponsor meeting notes](https://docs.google.com/document/d/1Km9JnbJveQQehDYmYfDwzHeKtdqP9gMEOxtl_Q42_jc/edit?usp=sharing)
### SIL-B: Web Typesetting ###
Product Owner: Cambell Prince

* The Flowdock [flow](https://www.flowdock.com/app/palaso/webtypesetting)
* The [Trello board](https://trello.com/b/1Z0Bm7l7/web-typesetting)
* The Github [repository](https://github.com/sil-student-projects/web-scriptureforge)

[Weekly plans](https://docs.google.com/document/d/1V9CZktE7lK47M-jPkIvSYDKpzHZKMFCHwIYLy4Eh1dg/edit)

[Shared folder](https://drive.google.com/folderview?id=0B4kWgYRUt1VVc3E2cmtIVnZLcTQ&usp=sharing_eid&ts=564a4bc1)

Primary repository branches.  See also the Github workflow below.

* Primary development branch `master-typesetting`
* Live branch `live-typesetting`

## The Workflow Technology ##

Working together as a team requires effective communication, a shared understanding of 'the plan', and a desire to get things done in an orderly mannery without annoying others on the team.

In the SIL projects its highly likely that we'll be working as a distributed team with some team members or mentors living in other parts of the world and other timezones.  To overcome difficulties this may cause we make heavy use of technology in our workflow.

### Flowdock ###

This is the primary communication channel.  This is the primary means by which the SIL sponsor and mentors will keep in touch with team members.  Every team member should have access to their 'flow'.

> If you don't have access contact your faculty supervisor.  They can give you a link that will give you access to the flow.

### Trello ###
Trello provides a light-weight planning work surface that allows us to use the Kanban workflow.

> You can create your own Trello account (linked to Google or Github is a good idea).  But you'll have to get your faculty supervisor to add you to the appropriate Trello board.

### Github ###
Github stores the code in a git repository.

> You can create your own Github account.  But you'll have to get another teammate or your faculty supervisor to add you to the appropriate repository.

### Teamcity ###
We have an internal Teamcity build server.  This will be used to build and test your code.  It is connected to the Github repository and will build pull requests and annotate the pull request with the status of the build; success or failure.

Generally you should not need access to the build server itself, http://build.palaso.org.  If you do contact your SIL sponsor for access.

### Deployment via Teamcity ###

Deployment of the code should be fully automated.  Merging into the branch `live-somebranch` should be sufficient to trigger a Teamcity build that will tag the code for release and deploy the product to the live site.

## The Workflow ##

So, how do we use all this technology?

### 1. The Daily Standup ###
Every day that you work on the project you should right a brief note in the flow.  Start it with `#standup` and comment on what you've done recently (since the last standup), and what your plan is for the next day or two.  If you need help from anyone else on the team say so, and reference them by `@some-name`, or you can reference the team as a whole with `@team`.

### 2. The Weekly Review ###
Once a week get together as a team, preferably a short time before your meeting with your SIL sponsor.  Write a combined note on the flow using the hashtag `#weekly`.

### 3. Kanban Workflow with Trello ###
This workflow ensures that work *actually gets done*.  It ensures that the project has a reasonable *flowrate*, and that no card gets *stuck* and left behind.

* Anyone can add anything to `On the Radar`.
* The Product Owner selects and orders cards into `Next Up`.
* Team Members score the cards (planning poker) and annotate with a score. e.g. `[2]` and add a checklist in the card called `Days` and one item in the list for each day. e.g. for a score of `[2]` there would be two items in the list `1` and `2`.
* Team Members self select and pick cards (in order) from `Next Up` into `Doing` preserving the order.
* Every standup check the next unchecked 'day' on the card.
* Once you've completed the work for this card you'll want to move it to `Done`. **However**, if there's a card above yours you may not do so without checking that its OK to leapfrog the card above.  If needs be you should be prepared to help your teammate on the higher priority card that they are working on in order to get it done.

### 4. Github Workflow with Pull Requests ###

We're using the [Github workflow](https://guides.github.com/introduction/flow/).  Additionally the build server will build pull requests and check that tests pass.  If the tests aren't passing, don't merge the pull request in.

Summary:

* Work on a feature branch `feature/somefeature`.
* Create a pull request (use the github web ui after commit).
* Wait for the build server to build it, and pass judgement.
* Have a teammate review your code. LGTM is fine (Looks Good To Me).
* Then merge.
