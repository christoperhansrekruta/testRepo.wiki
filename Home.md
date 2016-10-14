# Welcome to Rekruta Wiki!

Official repository of Rekruta Application

## Comparison with [Phacility](https://phacility.com/)

While [Phacility](https://phacility.com/) makes it easier to push changes, most of its core features are based on git.

Actions which are performed on [Phacility](https://phacility.com/) could be replicated (or even better, improved) here.

Phacility flow:

1. Create Project
1. Create Board for each member
1. Add Task
1. Assign Task to Team Member
1. Commit Referencing Task and Differential number (arc diff)
1. Push Code (arc land)

GitHub flow:

1. Create Project
1. Create Milestone
1. Create Board for each member
1. Add Task (Issue with Task Label)
1. Assign Task to Team Member
1. Commit Referencing Task (using # on commit message) (git commit)
1. Push Code (git push origin master)

Improvement on GitHub contains:

* [Task Label Management](#task-label-management)

    Task label shows extra info of the issue, and color of the tag helps to identify issue's importance (red > green)    

* [Milestone Management](#milestone-management)

    Milestone could be used to group relevant issues together, and set a due date on when they should be finished.
    Priority could be added by re-ordering issues on the selected milestone.
    Completion Percentage would help Project Manager to estimate on when this project would finish, or if its launch would be delayed.

Below are list of action performed on [Phacility](https://phacility.com/) and how we could replicate it using GitHub.

* [Project Management](#project-management)
* [Task Management](#task-management)

***

### <a name="task-label-management"></a> Task Label Management
* Create Task Label

    1. Navigate to `Issues` tab of the Repository
    1. Click on `Labels`
    1. Click on `New label`
    1. Edit label details (Label Name, Label Color)
    1. Click on `Create Label`

* Edit Task Label

    1. Navigate to `Issues` tab of the Repository
    1. Click on `Labels`
    1. Click on `Edit` button on target label
    1. Edit label details (Label Name, Label Color)
    1. Click on `Save Changes`

* Delete Task Label

    1. Navigate to `Issues` tab of the Repository
    1. Click on `Labels`
    1. Click on `Delete` button on target label
    1. Click on `Delete label` confirmation

### <a name="milestone-management"></a> Milestone Management
* Create Milestone

    1. Navigate to `Issues` tab of the Repository
    1. Click on `Milestone`
    1. Click on `New milestone`
    1. Edit milestone details (Milestone Name, Milestone Description, and Milestone Due Date)
    1. Click on `Create milestone`

* Edit Milestone

    1. Navigate to `Issues` tab of the Repository
    1. Click on `Milestone`
    1. Click on `Edit` of the selected milestone
    1. Edit milestone details (Milestone Name, Milestone Description, and Milestone Due Date)
    1. Click on `Save Changes`


### <a name="project-management"></a> Project Management
* Create Project

    1. Navigate to `Projects` tab of the Repository
    1. Click on `New Project`
    1. Edit Project Name and/or Detail
    1. Click on `Save`

* Edit Project
    
    1. Navigate to `Projects` tab of the Repository
    1. Click on arrow sign `v` beside the project name
    1. Click on `Edit`
    1. Edit Project Name and/or Detail
    1. Click on `Save`

* Delete Project

    1. Navigate to `Projects` tab of the Repository
    1. Click on arrow sign `v` beside the project name
    1. Click on `Delete`
    1. Confirm project deletion

### <a name="task-management"></a> Task Management
* Create Task

    1. Navigate to `Issues` tab of the Repository
    1. Click on `New issue`
    1. Edit issue details (Title, Description, Labels, Milestone, Assignees)
    1. Click on `Save`

* Edit Task
    
    1. Navigate to `Projects` tab of the Repository
    1. Click on arrow sign `v` beside the project name
    1. Click on `Edit`
    1. Edit Project Name and/or Detail
    1. Click on `Save`

* Delete Project

    1. Navigate to `Projects` tab of the Repository
    1. Click on arrow sign `v` beside the project name
    1. Click on `Delete`
    1. Confirm project deletion

