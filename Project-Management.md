##GitFlow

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

Kanban
