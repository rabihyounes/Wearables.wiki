# Scrum and Agile Project Management

## Contents

- [Weekly Deliverables](#weekly-deliverables)
    - [Sprint Log](#sprint-log)
    - [Personal Progress Report](#personal-progress-report)
    - [Weekly Checklist](#weekly-checklist)
- [Setting up Jira](#setting-up-jira)
- [Setting up the Gantt Chart](#setting-up-the-gantt-chart)
- [Product and Sprint Backlog](#product-and-sprint-backlog)
- [Sprint Burndown Chart](#sprint-burndown-chart)

---
## Weekly Deliverables

### Sprint Log

For every week, the team would upload a new file to the project [Box](https://box.duke.edu/) folder called **"Sprint \<sprint number> Log"** with the following information:
- Technical leadership roles
    - Hardware leader: _name of the team member leading hardware_
    - Software leader: _name of the team member leading software_
    - Communications leader: _name of the team member leading communications (BLE, WiFi, ...)_
    - HCI & UX leader: _name of the team member leading HCI and user experience_
- Scrum leadership roles
    - Product owner: team member name
    - Scrum master: team member name
    - Devil's advocate: team member name
- A figure/screenshot of the sprint burndown chart (see [Sprint Burndown Chart](#sprint-burndown-chart))
- A screenshot of the product backlog at the sprint's end (see [Product and Sprint Backlog](#product-and-sprint-backlog))
- A screenshot of the sprint backlog at the sprint's beginning
- A screenshot of the sprint backlog at the sprint's end _(might be empty or not)_
- Updated project timeline/Gantt chart (see [Setting up the Gantt Chart](#setting-up-the-gantt-chart))
- Meetings' minutes:
    - Sprint planning meeting (meeting date):
        - _meeting notes_
    - "Daily scrum" meeting 1 (meeting date):
        - _meeting notes_
    - "Daily scrum" meeting 2 (meeting date):
        - _meeting notes_
    - Sprint review meeting (meeting date):
        - _meeting notes_
    - Sprint retrospective meeting (meeting date):
        - _meeting notes_
> **Note**
> Each member must have at least one technical leadership role and one scrum leadership role. The roles could change during the semester according to the team's preferences.
---

#### Example
In `Sprint 1 Log (.docx or .pdf)`:

- Technical leadership Roles
    - Hardware leader: Team member A
    - Software leader: Team Member B
    - Communications leader: Team member C
    - HCI & UX leader: Team member D
- Scrum leadership roles
    - Product owner: Team member C
    - Scrum master: Team member D
    - Devil's advocate: Team member A, B
- Sprint burndown
![Burndown eg](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/burndown_eg_22.png)
- Product Backlog
![Product backlog eg](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/sprint_backlog_end_25.png)
- Sprint backlog (beginning)
![Sprint backlog start eg](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/sprint_log_start_23.png)
- Sprint backlog (end)
![Sprint backlog end eg](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/sprint_log_end_24.png)
- Gantt chart
![Gantt eg](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/gantt_eg_26.png)
- Meetings' minutes:
    - Sprint planning meeting (9/1/2026):
        - Team member A will prototype circuit with breadboard and order sensors
        - Team member B, C, D will research apps
    - "Daily scrum" meeting 1 (9/3/2026):
        - Team member A will make a list of sensors to order
        - Team member C will look into apps that support bluetooth devices
    - "Daily scrum" meeting 2 (9/5/2026):
        - Sensors ordered, Team member A will continue working on circuit
        - Continue researching apps
    - Sprint review meeting (9/7/2026):
        - Sensors ordered
        - Breadboard prototype done
        - Researched Garmin apps
        - Continue researching other product lines
    - Sprint retrospective meeting (9/7/2026):
        - What went well: most tasks accomplished; team member D was helpful with the hardware; team member B and C found many good resources
        - Improvements: more communication between the team; team member D can help out with Jira

---

### Personal Progress Report

At the start of the semester, each team member must create a file called **"Progress Report \<team member name>"** that shows the weekly progress of each team member. For every week, each team member must report their progress by adding to the top of the file the following information:
- Sprint number
- Date: _the date you wrote the progress report_
- What I worked on during this sprint: _briefly describe -- using "done" tasks from the sprint backlog -- your individual contribution to the project during the past week._
- What I plan to work on during the upcoming sprint: _briefly describe -- using "to do" tasks from the next sprint backlog -- your individual work plan for the upcoming week._
- Expected challenges: _briefly state any expected challenges for the upcoming sprint._
---
#### Example
In `Progress Report Team Member A (.docx or .pdf)`:
- Sprint 1
- Date: 9/7/2026
- What I worked on during this sprint:
    - Ordered sensors from the stock room
    - Built and tested circuit prototype on breadboard
- What I plan to work on during the upcoming sprint: 
    - Research similar devices
    - Help team member C with bluetooth
    - Learn how to use KiCad to make custom PCB
- Expected challenges:
    - Bluetooth connection on iOS devices
---

### Weekly Checklist

Here is a weekly checklist you can refer to at the end of each sprint:

#### Update Progress Report (for each team member)
- [ ] Sprint number
- [ ] Date
- [ ] What I worked on during this sprint
- [ ] What I plan to work on during the upcoming sprint
- [ ] Expected challenges

#### Sprint Log
- [ ] Technical leadership roles
    - [ ] Hardware leader
    - [ ] Software leader
    - [ ] Communications leader
    - [ ] HCI & UX leader
- [ ] Scrum leadership roles
    - [ ] Product owner
    - [ ] Scrum master
    - [ ] Devil's advocate
- [ ] Sprint burndown chart
- [ ] Product backlog at sprint's end
- [ ] Sprint backlog at sprint's beginning
- [ ] Sprint backlog at sprint's end
- [ ] Updated Gantt chart
- [ ] Meeting minutes
    - [ ] Sprint planning
    - [ ] Daily scrum 1
    - [ ] Daily scrum 2
    - [ ] Sprint review
    - [ ] Sprint retrospective
> **Note**
> After completing a task listed on the sprint backlog, the team member responsible for it should resolve it so that it would be appropriately reflected on the sprint burndown chart.
---

## Setting up Jira

### Step 1: Create an Atlassian Account
![Jira Home](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/atlassian_home_1-0.png)

Create an Atlassian account.

### Step 2: Create a New Jira Workspace

![New Jira workspace](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/jira_home_2.png)

Open up a new Jira workspace.

### Step 3: Select the Scrum Template

![Jira options](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/jira_options_3.png)

Choose the Scrum template.

### Step 4: Use the Scrum Template

![Scrum Template](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/scrum_choose_4.png)

Click on **Use Template**.

### Step 5: Select a Team-Managed Space

![Scrum Template 2](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/scrum_options_5.png)

Click on **Select a team-managed space**.

### Step 6: Configure the Workspace

![Space settings](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/scrum_setup_6.png)

Give the workspace a name, and let it generate a key.

### Step 7: Invite Team Members

![Jira invite](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/invite_7.png)

Invite your team members to the workspace.

> **Note**
> Each member must create an Atlassian account before they can be invited.

### Step 8: Workspace Complete

![Jira done](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/scrum_done_7.png)

You have setup your Scrum workspace!

---

## Setting up the Gantt Chart

### Step 1: Open the Timeline View

![Select timeline](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/gantt_select_13-0.png)

Select **Timeline** on the navigation bar.

### Step 2: Create Epics

![Add epic](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/gantt_13.png)

Add epics to your Gantt chart.

### Step 3: Modify Epic Dates and Details

![Gantt items](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/gantt_settings_14-1.png)

You can change the dates of the epics by dragging the timeline bars or by opening the epic details.

### Step 4: Configure Epic Properties

![Gantt details](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/gantt_details_15.png)

In the detailed view, you can change the color, assignee, start date, end date, and other settings.

### Step 5: Add Child Work Items

![Gantt details](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/gantt_child_17-2.png)

Adding child work items automatically populates them as tasks in the product backlog.

### Step 6: Set Child Work Item Types

![Subtask work type](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/gantt_work_type_18.png)

You can change the work type of child work items, such as **Task**.

---

## Product and Sprint Backlog

### Step 1: Open the Backlog

![Select backlog](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/backlog_select_8-0.png)

Select **Backlog** on the navigation bar.

### Step 2: Create Tasks

![Create in backlog](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/backlog_8.png)

Create tasks directly in the product backlog or use child work items created from the Timeline.

### Step 3: Assign and Update Tasks

![Added backlog items](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/backlog_items_8.png)

Change task status and assign tasks to team members.

### Step 4: Open Task Details

![Backlog details](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/backlog_items_8.png)

Open the detailed view to modify task settings.

### Step 5: Modify Additional Task Settings

![Backlog details](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/backlog_item_details_9.png)

Change other task settings in the detailed view.

### Step 6: Create a Sprint

![Sprint log](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/sprint_log_10.png)

Drag tasks into the sprint and click **Start Sprint**.

### Step 7: Configure Sprint Dates

![Start sprint](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/start_sprint_11.png)

Set the sprint start and end dates and click **Start**.

### Step 8: Manage Sprint Progress

![Sprint board view](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/sprint_boad_12.png)

Track progress from the board view and update tasks throughout the sprint.

### Step 9: Complete the Sprint

![Complete sprint](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/sprint_complete_16.png)

Choose whether unfinished tasks should move to a new sprint or return to the backlog.

---

## Sprint Burndown Chart

### Step 1: Add Reports to Navigation

![Add report](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/reports_18.png)

Open **Add → Reports → Add to navigation**.

### Step 2: Open More Reports

![Report home](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/reports_home_19.png)

In the Reports view, click **More reports**.

### Step 3: Select Sprint Burndown Chart

![Burndown](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/reports_more_20.png)

Choose the **Sprint burndown chart**.

### Step 4: Configure the Burndown Chart

![Sprint burndown](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Scrum_and_Agile_Project_Management/burndown_21.png)

Choose the correct sprint and select **Work item count** for the Estimation field.
