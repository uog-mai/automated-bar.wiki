## Roles
Traditionally the optimum way of organising and completing projects is to assign dedicated roles to each individual that have little overlap. This reduces overhead in task management organisation and also allows users to specialise in their domain segregating and minimising amount of knowledge and skills that others. This project was designed using modular philosophy that is pervasive throughout team roles, task management, code structure, electronics and more.

Roles were assigned to the following:

***

**Electronics Design and CAD** : [petemfleming](https://github.com/petemfleming)

**GUI and Frame Construction** : [jrmars](https://github.com/jrmars)

**Software and GitHub** : [eddymj96](https://github.com/eddymj96)

***


## Kanban
To organise and track the necessary components of the project, the built-in Kanban in the repo's Projects tab was used. This separates the project checklists into three separate columns: a *To Do*, *In-Progress* and a *Completed*. Each task was assigned to the appropriate team member according to their main role in the team. Users were encouraged to post any tasks they feel need done, regardless if it is to be done by them or another. The ability to easily added quick tasks and visually set checkpoints ensures that users always have a goal to be working towards and the list of *completed* tasks allows users to gauge how much progress they have made and at what stage in development they are.

<p align="center">
<img src="https://github.com/uog-mai/automated-bar/blob/develop/assets/Kanban.png">
</p>

## GitFlow

GitFlow is in conjunction with GitHub was used to store files and for version control. It involves using ```git``` branches to organise the project workflow and allows for modular feature implementation, insulating your master branch from the development process removing possible errors or disorganised code and allows for ease of continuous integration whilst always having a working release available. 

The main GitFlow concept consists of the following: 

* `master` branch is reserved solely for release version of the project. It should be completely bug free and it should always be able to build and compile. 

* `develop` branch which is used as the main development branch which is the only branch that merges with master for full release

* `feature` branches which are branched from `develop` and are used to add features whilst insulating it, allowing for concurrent implementation of features with minimal conflicts.
<p align="center">
<img src="https://github.com/uog-mai/automated-bar/blob/develop/assets/gitflow.png">
</p>

This was adapted to the automated-bar project by separating the functionality of the physical components (that required to be programmed) and the GUI and assigning them as features. 

<p align="center">
<img src="https://github.com/uog-mai/automated-bar/blob/develop/assets/barGitFlow.png">
</p>

