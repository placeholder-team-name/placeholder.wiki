
## How will you communicate with teammates you depend on? Describe specific tools or contexts.

* Talk in a group chat using **Facebook Messenger** for issues because we have a small team and do not need enterprise functionality. The benefit of a group chat is that we at all times know what everyone is working on. Seeing every conversation ensures that we become familiar with every part of our system. That way we avoid single point of failures. Our team prefers Messenger over Slack because we already rely on it for our other communication. However, if it becomes too cluttered, we can split off into private messages using the **Slack** channel.
* We also have a **Trello** board to manage tasks, which can also be a form of communication between each other so we know what tasks are blocking others
* **Github issues** is also another way we can manage smaller issues that are blocking. 
* We decided on these tools because during our first few meetings we specified the working style that each member is best productive at. From talking through them, we determined Messenger is the most frequent and convenient tool for communication. Trello boards will help keep us on track as all our members have experience working with it. Github issues were identified and agreed upon as a productive way for development issues to be brought up. 

## What coordination and planning practices will you follow? Identify daily scrums, sprint planning meetings, ad hoc meetings, or other ways of coordinating work.

* Weekly meetings:
  * We understand that everyone has a busy schedule, so we determined that a weekly meeting will work best to coordinate and plan. Meeting daily or more than once a week is an unrealistic goal, which through working with the team so far we decided that weekly meetings would be best.
  * We will also bring up planning upcoming weeks during this weekly meeting as well as a check in of current progress. 
  * Planning for weekly meetings will be done by Claire, our project manager. In terms of who leads the weekly meetings will be determined beforehand through issues that came up that week as well as looking at requirements progress in **Trello**.
* Coordination:
  * As mentioned, we will use **Trello** and **Github issues** to coordinate development issues and tasks.


## Who will own each of the components in your architecture? Owning them means being responsible for writing them and making sure they are functional and correct.

* We specified who owned what when we create the Architecture document.
 * For reference: 

| **Components**               | **Owner** |
|------------------------------|-----------|
| Authentication               | Chai      |
| WriteAndPreviewComponent     | William   |
| WriteComponent               | William   |
| PreviewComponent             | William   |
| RecipientComponents          | Vincent   |
| SendComponent                | Claire    |
| NotificationPermissions      | Chai      |
| Push-Notifications (backend) | Vincent   |
| SendEmail (backend)          | Claire    |
 
* People can move around or request others to work on certain parts if there are some moments when one person has issues arise where they cannot finish their work.
* We will be coordinating with teammates we depend on through online communication specified above to make sure those components are functional and correct for everyone’s usage.
* Owners were determined during architecture building, and this was decided through ruling out what people wanted to work on and what each person’s skill set provided. 
  * William is our lead engineer, and had the most knowledge about functionalities needed for the Write/Preview Components.
  * Chai has experience in Firebase authentication. NotificationPermissions also deals with Firebase functionalities.
  * Vincent is knowledgeable in frontend aspects and so his expertise would be helpful in working with the different Recipient components we have. He also is skilled in working with CRON jobs, hence why he is responsible for the backend push notifications.
  * Claire is our main backend developer experienced in working with REST API as well as SendGrid, the Mail Service we will be using. SendComponent mainly deals with talking to the backend, which is also why she owns this component as well.

## By what date will you have a release candidate (beta version)?

* A week or two before the due date, to make sure it is fairly functional. The rest of the time will be for ironing out bugs

## What practices will you use to know if you're making progress toward that release candidate?

* We will check in on requirements progress and also check off the requirements in **Trello**. We plan on using **Trello** to specify deadlines and owners to make it clear who has to finish *what* until *when*. 
  * Each owner is in charge of marking off progress.
* Any issues prompted and resolved in **Github issues** will be marked to display the matching progress.
  * Issuer is in charge of marking off progress.
* During our weekly meetings, we will run through requirements progress as well to ensure that we are making progress toward the release candidate.

## What practices will you follow to improve your process if it's not working?

* At the any point, we can conduct a verbal evaluation with our teammates to ensure that the process we have is working to meet our release candidate. 
* If we determine that our process is not working, we will address this issue during our weekly meetings and come up with a revised process. If necessary, we can move around work to make sure we are meeting requirements goals. 
* We will also conduct check ins with dependent component owners to see how we’re doing on progress. This will ensure that each person has a responsibility to check in with another teammate to keep all of us on track.




