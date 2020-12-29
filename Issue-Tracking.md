
# Issue Tracking

This page describes how we track issues in the `AL` repository.

## Popular queries

## Inbox tracking

New issues submitted by the community are triaged by a team member. The team rotates the inbox tracker on a weekly basis.
The inbox tracker is responsible for the global inbox containing all open issues and pull requests that

are neither feature requests nor test plan items nor plan items and
have no owner assignment.
The inbox tracker may perform any step described in our issue triaging documentation but its main responsibility is to route issues to the actual feature area owner.

Feature area owners track the feature area inbox containing all open issues and pull requests that

are personally assigned to them and are not assigned to any milestone
are labeled with their feature area label and are not assigned to any milestone. This secondary triage may involve any of the steps described in our issue triaging documentation and results in a fully triaged or closed issue.

## Issue triage
Triaging an issue is a multi-step process that is collaboratively performed by the inbox tracker, the feature area owners, and our issue bot. Triaging an issue usually takes around one business day but may take longer, for example, when the feature area owner is not around. Goal of triaging is to provide you with a clear understanding of what will happen to your issue. For example, after your feature request was triaged you know whether we plan to tackle the issue or whether we'll wait to hear what the broader community thinks about this request.

From your perspective it's straightforward to understand whether or not your issue is triaged:

<!-- ```graphviz
digraph finite_state_machine {
    
    rankdir=LR;
    size="5,2"

    NotTriaged [ label = "Received"  penwidth = 1.0 shape = circle color = red ]
    Triaged [ penwidth = 1.0 shape = doublecircle color = green ]

    NotTriaged -> Triaged [ label = " Closed or Milestone assigned" ]
}
``` -->
![gh-triaged](https://user-images.githubusercontent.com/4674940/67361352-3b582580-f51d-11e9-9f6c-4b62cca23170.png)

## Our Triaging Flow

Below is the basic flow your issue goes through. At any step in the flow we may also close the issue or request more information. We omitted that from the flow chart to keep it as clean as possible.

<!-- ```graphviz
digraph finite_state_machine {
    
    rankdir=TD;
    size="12,8"

    CommunityReview [ label = "Community \nReview" shape = circle, color = blue, penwidth= 1.0 ]
    node [shape = circle, color = black]; Received Assigned Labeled;
    node [shape = doublecircle, penwidth = 1.0]
    node [color = red ]; Closed; 
    node [color = green ]; Accepted;

    Received -> Assigned [ label = " Inbox tracker or bot assign owner" ]
    Assigned -> Labeled [ label = " Owner assigns type and feature area label" ];
    Labeled -> Accepted [ label = " Owner assigns `Backlog` milestone" ];
    Labeled -> CommunityReview [ label = " Owner or bot assigns\n`Backlog Candidates` milestone\nto feature requests" ];
    CommunityReview -> Accepted [ label = " Bot assigns `Backlog` milestone after 20+ upvotes"]
    CommunityReview -> Closed [ label = " After 50 days, bot notifies\n After 60 days, bot closes the issue" ]
    { rank=same; Accepted CommunityReview }
}
``` -->
![gh-issue-flow](https://user-images.githubusercontent.com/4674940/67361378-4f038c00-f51d-11e9-981e-f0b6964f27ce.png)

The chart uses three major states. They are easily identifiable:

|State|What your GitHub issue looks like|
|---|---|
|Closed|matches the query `is:closed`|
|Community Review|matches the query `milestone:"Backlog Candidates"`|
|Accepted|has any milestone except `Backlog Candidates`|

In the rest of this document, we'll go into more detail about each of the activities of triaging and how we make decisions.

## Closing Issues

We close issues for the following reasons:

|Reason|Label|
|---|---|
|The issue is obsolete or already fixed. ||
|We didn't get the information we need within 7 days. | `needs more info`|
|It's a duplicate of another issue. | `*duplicate`|
|The feature request is best implemented by an extension.| `*extension-candidate`|
|What is described is the designed behavior. | `*as-designed`|
|The issue was caused by an extension.| `*caused-by-extension`|
|The issue is a developer question.| `*dev-question`|
|The issue is a user question.| `*question`|
|The issue is not related to the goals of our project and/or therefore unactionable| `*off-topic`|
|The issue does not contain any valid or useful information or was unintended.| `invalid`|
|Given the information we have we can't reproduce the issue. | `*not-reproducible`|
|The feature request is out of scope. (See [below](#managing-feature-requests)) | `*out-of-scope`|
|The issue is tracked in a repository we rely on. | `upstream-issue-linked`, `upstream`|

We close issues with the help of a bot that responds to a particular comment such as `/duplicate of #1234` or to assigning a label with adding a pre-canned comment to the issue and closing the issue.

## Requesting Information

If an issue misses information that we need to understand the issue, we assign the `needs more info` label. We usually add the `/needsMoreInfo` comment to the issue which lets the bot add the label as well as a comment with links to documentation. If the issue is a performance issue we ask you to follow [this documentation](https://github.com/Microsoft/vscode/wiki/Performance-Issues).

The bot is monitoring all issues labeled `needs more info`. If we don't receive the needed information within 7 days the bot closes the issue.

## Categorizing Issues

Each issue must have a **type** label. Most type labels are grey, some are yellow. Bugs are grey with a touch of red.

|Type|Description|
|---|---|
|[`needs more info`](https://github.com/microsoft/vscode/labels/needs%20more%20info) | not possible to assign a type label due to missing information; see [above](#requesting-information)|
|[`bug`](https://github.com/microsoft/vscode/labels/bug) | the implementation of a feature is not correct|
|[`feature-request`](https://github.com/microsoft/vscode/labels/feature-request) | request for a new feature|
|[`under-discussion`](https://github.com/microsoft/vscode/labels/under-discussion) | not decided whether the issue is a bug or feature|
|[`debt`](https://github.com/microsoft/vscode/labels/debt) | improve the implementation/architecture|
|[`*question`](https://github.com/microsoft/vscode/labels/%2Aquestion) | we should direct questions to StackOverflow|
|[`upstream`](https://github.com/microsoft/vscode/labels/upstream), [`upstream-issue-linked`](https://github.com/microsoft/vscode/labels/upstream-issue-linked) | an issue used to track an issue in an upstream component|
|[`electron`](https://github.com/microsoft/vscode/labels/electron) | an issue with electron|
|[`engineering`](https://github.com/microsoft/vscode/labels/engineering) | issues related to our engineering system or our processes|

We also use the following **type** labels, although they don't directly play a role in the triaging process as they are usually assigned to issues created by our team or by tooling.

|Type|Description|
|---|---|
|[`iteration-plan`](https://github.com/microsoft/vscode/labels/iteration-plan) | a plan tracking the work for an iteration |
|[`iteration-plan-draft`](https://github.com/microsoft/vscode/labels/iteration-plan-draft) | a draft of an iteration plan|
|[`plan-item`](https://github.com/microsoft/vscode/labels/plan-item) | an issue to organize and structure planned work|
|[`testplan-item`](https://github.com/microsoft/vscode/labels/testplan-item) | an issue describing how to test a feature|
|[`endgame-plan`](https://github.com/microsoft/vscode/labels/endgame-plan) | a plan tracking the endgame of an iteration|
|[`perf-profile`](https://github.com/microsoft/vscode/labels/perf-profile) | a issue representing a performance profile|


## Assigning Feature Areas

Each issue must have a **feature area** label. Feature area labels are dark blue. See the list of feature area labels [here](https://github.com/Microsoft/vscode/wiki/Feature-Areas).


## Assigning a Milestone

In addition to milestones representing our iterations and releases such as **`November 2019`**, we have three milestones with special meaning:
- Issues assigned to **`Backlog`**: Our team is in favor of implementing the feature request/fix the issue. The issue is not yet assigned to a concrete iteration. If and when a Backlog item is scheduled for a concrete iteration depends on how well the issue aligns with our **[Roadmap](https://github.com/microsoft/vscode/wiki/Roadmap)**. We review and update our roadmap at least once every 12 months. The Backlog helps us shaping our Roadmap but it is not the only source of input. Therefore, some Backlog items will be closed as **out-of-scope** once it becomes clear that they do not align with our Roadmap.
- Issues assigned to **`On Deck`**: Our team wants to implement the feature/fix the issue. The issue is on the short list to be assigned to a concrete iteration. Note: **`On Deck`** is used sparsely. More commonly, issues go from **`Backlog`** directly to concrete iterations.
- Issues assigned to **`Backlog Candidates`**: Our team does not intend to implement the feature request/fix the issue but wants the community to weigh in before we make our final decision. See also [Managing Feature Requests](#managing-feature-requests).


## Important Issues

- We assign the `important` label to issues that
  - result in data loss
  - a breakage of extension
  - critical security, performance issues
  - UI issue that makes a feature unusable


## Asking for Help

We label **`Backlog`**issues, particularly feature requests, that we encourage the community to take up with `help-wanted`. If issues are suitable for beginners we may add the `good-first-issue` label and we add code pointers that help beginners to get started with a PR.

Sometime, we get issues that we can't or don't have the time to reproduce due to the complexity or time requirements of the setup but that we indeed suspect to be issues. We label those issues with `investigation-wanted`. What we are looking for is help in reproducing and analyzing the issue. In the best of all worlds we receive a PR from you. :smiley:

Please note, we only accept PRs for issues that are accepted, i.e. have a milestone assigned that is not **`Backlog Candidates`**.


## Type-specific Characteristics / Triaging

### Managing Feature Requests
Feature requests like all issues are a means of communication between us and our community as well as among the members of the community. Thus, in principle, we could keep all feature requests open no matter what will happen to the feature they describe. Unfortunately, this makes it hard for you to understand what has realistic chances to ever make it into the repository. We therefore close feature requests we cannot address with `out-of-scope` while we assign feature requests we don't plan to address but want to give you time to weigh in to the **`Backlog Candidates`** milestone.

If you are the author of a feature request you might not like that we close or don't plan to address your request. It might even feel like a slap in your face. We understand that. All of us have been there - in this project or others we have contributed to. So, be assured, we love all of your input. Don't take personal offense when we close or assign the **`Backlog Candidates`** milestone to your issue :peace_symbol:. If you feel your feature request deserves to stay open, improve your use case and ping us or gather more up-votes.

This is our decision making tree. More details below.

<!-- ```graphviz
digraph finite_state_machine {
    
    rankdir=TD;
    size="12,8"

    Inline [ shape = box, label = "Does it match our general philosophy?" ]
    Affordable [ shape = box, label = "Can we afford to implement and maintain it?" ]
    OnRoadMap [ shape = box, label = "Does it align with our roadmap?" ]
    ForwardLooking [ shape = box, label = "We love it nevertheless!" ]
    CommunityInterest[ shape = box, label = "Already more than 20 upvotes?" ]
    ReviewThreashold[ shape = box, label = "More than 20 upvotes in 60 days?" ]
    Received [ shape = circle ]
    Closed [ shape = doublecircle, color = red ]
    Accepted [ shape = doublecircle, color = green ]
    CommunityReview [ shape = circle , color = blue ]
   
    Received -> Inline
    Inline -> Closed [ label = "no" ]
    Inline -> Affordable [ label = "yes" ]
    Affordable -> Closed [ label = "no" ]
    Affordable -> OnRoadMap [ label = "yes" ]
    OnRoadMap -> Accepted [ label = "yes" ]
    OnRoadMap -> ForwardLooking [ label = "no" ]
    ForwardLooking -> Accepted [ label = "yes" ]
    ForwardLooking -> CommunityInterest [ label = "no" ]
    CommunityInterest -> Accepted [ label = "yes" ]
    CommunityInterest -> CommunityReview [ label = "no" ]
    CommunityReview -> ReviewThreashold [ ]
    ReviewThreashold -> Accepted [ label = "yes" ]
    ReviewThreashold -> Closed [ label = "no" ]
    { rank = same; CommunityReview Accepted}
}
``` -->
![gh-decision-tree](https://user-images.githubusercontent.com/4674940/67361393-5e82d500-f51d-11e9-955a-6a14c00ba390.png)


To put the diagram in words:

1. Does the proposal match with our general product direction? For example, VS Code is a light-weight extensible text editor and as such we are not interested in turning it into a platform to implement a web browser.

If the answer is `no` we close the issue as `out-of-scope`.

2. Can our team afford to implement the feature? I.e. are the direct and the opportunity costs to implement the functionality and maintain it going forward reasonable compared to the size of our team?

If the answer is `no` we close the issue as `out-of-scope`.

3. Does the functionality described in the feature request have any reasonable chance to be implemented in the next 24 months? 24 months is longer than our [roadmap](https://github.com/Microsoft/vscode/wiki/Roadmap) which outlines the next 6-12 months. Thus, there is some crystal ball reading on our part, and we'll most likely keep more feature requests open than what we can accomplish in 24 months.

If the  answer is `yes` we assign the issue to the **`Backlog`** milestone.

4. Do we think the feature request is bold and forward looking and would we like to see it be tackled at some point even if it's further out than 24 months? (Clearly, this is quite subjective.)

If the answer is `yes` we assign the issue to the **`Backlog`** milestone.

5. Has the community at large expressed interest in this functionality? I.e. has it gathered more than 20 up-votes. 

If the answer is `yes` we assign the issue to the **`Backlog`** otherwise the **`Backlog Candidates`** milestone.

A bot monitors the issues assigned to **`Backlog Candidates`**. If a feature request surpasses the 20 up-votes, the bot removes the **`Backlog Candidates`** milestone and adds the **`Backlog`** milestone. If an issue is assigned to the **`Backlog Candidates`** milestone for more than 60 days, the bot will close the issue.

### Up-voting a Feature Request

When we refer to "up-voting" a feature request, we specifically mean adding a GitHub `+1`/"👍" reaction to the issue description. In the GitHub UI this looks like so:
<img width="867" alt="GitHub UI for a issue with a +1 reaction" src="https://user-images.githubusercontent.com/8586769/87996982-b0568c80-caa8-11ea-87b8-a01371e6e338.png">


### Won't fix Bugs

We close bugs as `wont-fix` if there is a negative cost-benefit balance. It's not that we don't care about users who are affected by an issue but, for example, if the fix is so complex that despite all of our tests we risk regressions for many users, fixing is not a reasonable choice. When we close a bug as `wont-fix` we'll make our case why we do so.

### Upstream Issue

We label some issues as `upstream`. Upstream means that the issue is in a package or library that we consume and that we cannot fix independently. We close an `upstream` issue if we can establish a clear traceability link between the issue in our repository and an issue in the issue tracker of the package or library. In some cases this is not possible, for example, we might have identified an issue as a Chromium issue but Chromium does not accept the issue yet because the repro case is too complex.
## Issue grooming
Our GitHub community is one of the biggest reasons of our success. Every single day, you create between 50 - 250 issues with inspiring ideas for new functionality, you tell us what works as expected and what doesn't, and you tell us how to improve what's already there. We appreciate every single issue you create. Thank you!

Despite our best efforts to deal with all of those issues, over the course of time we fall behind. When you look at an issue it's sometimes unclear whether or not we intent to provide the functionality you propose, whether or not we fix the bug, whether or not the issue is a duplicate of another one.

In order to restore a reasonable level of clarity we annually perform a House Keeping Iteration in which we go through all open issues. We categorize, label, fix, and close issues. This results in a wave of notification which is hard to deal with (our apologies) but in the end there is better understanding of what will happen to your ideas.

Below are more details about what we do during a House Keeping Iteration.

# Closing Issues

We close issues for the following reasons:

|Reason|Label|
|---|---|
|The issue is obsolete or already fixed. ||
|We didn't get the information we need within 7 days. | `needs more info`|
|It's a duplicate of another issue. | `*duplicate`|
|The feature request is best implemented by an extension.| `*extension-candidate`|
|What is described is the designed behavior. | `*as-designed`|
|The issue was caused by an extension.| `*caused-by-extension`|
|The issue is a developer question.| `*dev-question`|
|The issue is a user question.| `*question`|
|The issue is off-topic, does not contain any actionable information or was unintended.| `invalid`|
|Given the information we have we can't reproduce the issue. | `*not-reproducible`|
|The feature request is out of scope. (See [below](#out-of-scope-feature-requests)) | `*out-of-scope`|

We close issues with the help of a bot that responds to a particular comment such as `/duplicate of #1234` or to assigning a label with adding a pre-canned comment to the issue and closing the issue.

## Out-of-Scope Feature Requests

Feature requests like all issues are a means of communication between us and our community as well as among members of the community. Thus, in principle, we could keep all feature requests open no matter what will happen to the feature they describe. But this makes it hard for you to understand what has realistic chances to ever make it into the repository. We therefore close feature requests we won't address. 

If you are the author of a feature request you might not like that we close your issue. It might even feel like a slap in your face. We understand that. All of us have been there as well - in this project or others we have contributed to. So, be assured, we love all of your input. Don't take personal offense when we decide to close your issue :peace_symbol:. If you feel your feature request deserves to stay open, improve your use case or gather more up-votes. Then ping us and we'll consider reopening the feature request.

Here are the criteria we use to make the decision about closing a feature request:
1. Does the functionality described in the feature request have any reasonable chance to be implemented in the next 24 months? 24 months is longer than our [roadmap](https://github.com/Microsoft/vscode/wiki/Roadmap) which outlines the next 6-12 months. Thus, there is some crystal ball reading on our part, and we'll most likely keep more feature requests open than what we can accomplish in 24 months.
2. Has the community at large expressed interest in this functionality? I.e. has it gathered more than 10 up-votes or more than 10 comments? This criterion alone covers more than 650 of the 2850 open feature requests as of right now, October 9th, 2019. 
3. Do we think the feature request is bold and forward looking and would we like to see it be tackled at some point even if it's further out than 24 months? (Clearly, this one is the most subjective criterion.)

If the answer to any of the three questions is `yes` then we ask about affordability:

4. Can our team afford to implement the feature? I.e. are the costs to implement the functionality reasonable compared to the size of our team?

In summary, a feature needs to pass one of 1-3 and 4. Otherwise, we'll close it as `out of scope`. We'll unsubscribe from these issues to reduce the overall number of issue notifications we receive every day.

## Won't fix Bugs

We close bugs as `won't fix` if there is a negative cost-benefit balance. It's not that we don't care about users who are affected by an issue but, for example, if the fix is so complex that despite all of our tests we risk regressions for many users, fixing is not a reasonable choice. When we close a bug as `won't fix` we'll make our case why we do so.

## Upstream Issue

We label some issues as `upstream`. Upstream means that the issue is in a package or library that we consume and that we cannot fix independently. We close an `upstream` issue if we can establish a clear traceability link between the issue in our repository and an issue in the issue tracker of the package or library. In some cases this is not possible, for example, we might have identified an issue as a Chromium issue but Chromium does not accept the issue yet because the repro case is too complex.

# Categorizing Issues

Each issue must have a **type** label. Most type labels are grey, some are yellow. Bugs are grey with a touch of red.

|Type|Description|
|---|---|
|`bug` | the implementation of a feature is not correct|
|`feature-request` | request for a new feature|
|`under-discussion` | not decided whether the issue is a bug or feature|
|`debt` | improve the implementation/architecture|
|`needs more info` | not possible to assign a type label due to missing information|
|`question` | we should direct questions to SO|
|`upstream` | an issue used to track an issue in an upstream component|
|`electron` | an issue with electron|
|`engineering` | issues related to our engineering system or our processes|

# Labeling Issues
- We assign the `important` label to issues that
  - result in data loss
  - a breakage of extension
  - critical security, performance issues
  - UI issue that makes a feature unusable
- We label issues that the community can take up as `help-wanted`.
- If issues are suitable for beginners we may add the `good-first-issue` label and we add code pointers that help beginners to get started with a PR.


# Fixing Issues
- We assign bugs that we plan to fix during the grooming to the milestone of the current iteration.
## Planning

During the iteration planning process we use the following sources as input:

Review feature requests with many reactions. Issues we plan to work on during an iteration are assigned to the current milestone.

We use issues for iteration plans. Iteration plans have a label iteration-plan with tasks [ ] for the different items. The individual items are tracked in existing issues (bugs, feature requests). If there is no existing issue then a new issue with the label plan-item is created. All our iteration plans can be found here

Issues fall into the following types:
- investigate - issue requires further investigation, not clear yet if it's a bug or an environment-specific issue
- question - question about functionality, not a product defect
- bug - product defect
- enhancement - a functional change/improvement to an existing feature area
- suggestion - larger suggestion, something we might want to consider in the future
- event-request - request for a new event
- function-expose - request to mark a function as external
- V1-blocker - if the particular issue blocks conversion of an existing V1 App 

The lifecycle for issues is (mix of label + milestone + open/closed state):
- input-needed -  we need more information about the problem from the author
- accepted -  we accepted the issue for development  
- ships-in-future-update + milestone marked -  the issue was fixed in our source code repository and ships in the marked Milestone  
- Closed and delivered - when the issue shipped in a public Dev Preview release

https://github.com/microsoft/vscode/wiki/Issue-Tracking
https://github.com/microsoft/vscode/wiki/Issue-Grooming

### Labels

Initially, issues are
[unlabeled](https://github.com/docker/for-win/issues?q=is%3Aopen+is%3Aissue+no%3Alabel). Issues
are labeled in order to make tracking them easier. The meaning of the
labels is roughly:

| Label            | Meaning                                            |
|------------------|----------------------------------------------------|
| [area/compose](https://github.com/docker/for-win/labels/area/compose)     | related to [docker/compose](https://github.com/docker/compose) |
| [area/database](https://github.com/docker/for-win/labels/area/database)     | related to the configuration database |
| [area/docker](https://github.com/docker/for-win/labels/area/docker)      | related to the Docker engine ([docker/docker](https://github.com/docker/docker)) |
| [area/firewall](https://github.com/docker/for-win/labels/area/firewall)         | related to Firewall |
| [area/gui](https://github.com/docker/for-win/labels/area/gui)         | related to the Graphical User Interface |
| [area/linux](https://github.com/docker/for-win/labels/area/linux)       | related to the Linux component |
| [area/mounts](https://github.com/docker/for-win/labels/area/mounts)      | related to `-v` bind mounts |
| [area/network](https://github.com/docker/for-win/labels/area/network)     | related to container networking |
| [area/notary](https://github.com/docker/for-win/labels/area/notary)      | related to [docker/notary](https://github.com/docker/notary) |
| [area/storage](https://github.com/docker/for-win/labels/area/storage)     | related to image and container storage ([storage drivers](https://docs.docker.com/engine/userguide/storagedriver/imagesandcontainers/)) |
| [area/volumes](https://github.com/docker/for-win/labels/area/volumes)     | related to Docker volumes ([volume drivers](https://docs.docker.com/engine/reference/commandline/volume_create/)) |
| [area/wincon](https://github.com/docker/for-win/labels/area/wincon)         | related to Windows Containers |
| [area/windows](https://github.com/docker/for-win/labels/area/windows)         | related to Windows integration |
| [area/installer](https://github.com/docker/for-win/labels/area/installer)         | related to the installer/un-installer |
| [kind/bug](https://github.com/docker/for-win/labels/kind/bug)         | this issue describes a defect |
| [kind/docs](https://github.com/docker/for-win/labels/kind/docs)        | this issue describes a documentation change |
| [kind/enhancement](https://github.com/docker/for-win/labels/kind/enhancement) | this issue describes a change to existing functionality |
| [kind/feature](https://github.com/docker/for-win/labels/kind/feature)     | this issue describes totally new functionality |
| [kind/performance](https://github.com/docker/for-win/labels/kind/performance) | this issue describes a performance problem or measurement |
| [status/0-triage](https://github.com/docker/for-win/labels/status/0-triage) | The issue needs triaging |
| [status/0-wont-fix](https://github.com/docker/for-win/labels/status/0-wont-fix) | This issue will not be fixed and therefore can be closed |
| [status/0-more-info-needed](https://github.com/docker/for-win/labels/status/0-more-info-needed) | The issue needs more information before it can be triaged |
| [status/1-acknowledged](https://github.com/docker/for-win/labels/status/1-acknowledged) | The issue has been triaged and is being investigated |
| [status/2-in-progress](https://github.com/docker/for-win/labels/status/2-in-progress) | The issue has been assigned to a engineer and is waiting a fix |
| [status/3-fixed](https://github.com/docker/for-win/labels/status/3-fixed) | The issue has been fixed in `master` |
| [status/4-fix-released-beta](https://github.com/docker/for-win/labels/status/4-fix-released-beta) | The fix has been released! |
| [status/4-fix-released-stable](https://github.com/docker/for-win/labels/status/4-fix-released-stable) | The fix has been released! |
| [status/5-will-be-closed](https://github.com/docker/for-win/labels/status/5-will-be-closed) | The issue will be closed in a few days |

Managing a popular GitHub repo with a small team is not an easy task. It requires a good balance between creating new features while handling many investigations and bug fixes associated with existing ones.

During the last couple of years the amount of incoming issues has been constantly growing. While this is a sign of a healthy framework and ecosystem surrounding it, it's becoming harder to react to all those issues.
To be able to keep up with ever-evolving expectations, we're introducing a set of rules to help us better handle the incoming issues going forward.

**Note:** Customers that need help with **urgent investigations** should contact [Microsoft Support](https://dotnet.microsoft.com/platform/support).

## Goals
The goals of these rules are listed below in priority order:
- Make it easy to make triage decisions for each issue filed in this repository
- Be able to easily prioritize issues for each milestone
- Set proper expectations with customers regarding how issues are going to be handled

## Triage Process
The feature teams should be able look through every single issue filed against this repository and be able to make a quick call regarding the nature of the issue.
We will first categorize the issues and further handle these depending on the category the issue is in. The subsections below reprsent these categories and the rules we apply for them during our triage meeting.

### Information Gathering
In this phase we instruct the user on how to collect the appropriate diagnostics and see if they are able to address the issue with that additional information.  When we need user input we will mark the issue with `Needs: Author Feedback` label. Issues in this phase may be closed automatically if we do not receive timely responses, they often do not provide enough information for us to investigate further.
We'll try to respond quickly to such issues (within days). If a user has collected all of the relevant diagnostics and the issue is still not apparent, then we will consider it for further [investigation](#investigations) by the team.

### Feature requests
As soon as we identify an issue represents an ask for a new feature, we will label the issue with the `enhancement` label.
Most of the time, we will automatically move these issues into the `Next Sprint Planning` milestone for further review during the [next sprint planning meeting](#milestone-planning).
If we think the feature request is not aligned with our goals, we may choose to close it immediately.
In some situations, however, we may choose to collect more feedback before acting on the issue. In these situations we will move the issue in the `Backlog` so that we can review it during the [release planning](#release-planning).

### Bug reports
If it's immediately clear, that the issue is related to a bug in the framework, we will apply the `bug` label to the issue.

At this point, we will try to make a call regarding it's impact and severity. If the issue is critical, we may choose to include it in our current milestone for immediate handling or potentially patching.
If the bug is relatively high impact, we will move the issue into the `Next Sprint Planning` milestone to review during our [next sprint planning](#milestone-planning) meeting.
If the impact is unclear or the is a very corner case scenario, we may move it to the `Backlog` milestone to further evaluate the impact by reviewing customer upvotes / comments at a later time.

### Investigations
In many situations it's not immediately clear whether a specific issue reported is a bug or not. To be certain, the team will need to spend time to investigate it before making a call regarding the faith of the issue. In these situations we will apply the `investigate` label to the issue.
In many situations, these issues turn out to be a result of some kind of misconfiguration in the user code.
In some rare situations, however, these turn out to be caused by very impactful issues. So we will make a call during the triage whether we need to immediately investigate certain issues or not.
If not, we will move the investigation to the `Next Sprint Planning` to review during the [next sprint planning meeting](#milestone-planning).

### Documentation requests
Some issues turn out to indicate user confusion around how to configure different aspects of the framework.
When we determine such isssues, we will mark these with the `Docs` label and move them into the `Next Sprint Planning` milestone to handle at a later time. The goal here will be to fill in the gaps or clarify our documentation, so that customers can be successful by using the guidance provided in the documentation.
If we identify a documentation issue which too many customers are having trouble with, we may choose to address that in current milestone.

## Milestone Planning
Our milestones are usually a month long.
Before each milestone we have one or more planning meetings, where we look through all the accumulated issues in the `Next Sprint Planning` milestone and choose the most important and impactful ones to handle during the next milestone. This will be a mixture of feature requests, bug fixes, documentation issues as well as some investigations.

Note, that we will investigate only issues, which have accumulated more than certain number of upvotes and/or comments, which will indicate that there is some wider impact associated with it.
We may not investigate issues which haven't received many votes/comments and choose to close these. The reason is that the impact is very scoped and potentially something is wrong in the user code. Consider asking these questions on StackOverflow.

For some feature requests and bug reports, depending on the user involvement, we may choose to move these to the backlog at this point. What this means, is that they will not be looked at again up until the next major release planning.

## Release Planning
Once we approach to the end of the release cycle (.NET Core 3, .NET 5) we will look through the accumulated issues in the `Backlog` milestone. This is a long process as the amount of issues accumulated in this milestone is quite large.

We will try to prioritize issues with most community requests / upvotes assuming these are aligned with our goals.
Issues, which we will think are candidates for the upcoming release, will be moved to the `Next Sprint Planning` milestone.

## Process Visualization
The following diagram summarizes the processes detailed above:
![image](https://user-images.githubusercontent.com/34246760/84076162-23d58c00-a98a-11ea-909d-6d17b91d4f84.png)


## References
We rely on some automation to help us with this process. You can learn more about some of these by reading our [Issue Management Policies](https://github.com/dotnet/aspnetcore/blob/master/docs/IssueManagementPolicies.md) document.