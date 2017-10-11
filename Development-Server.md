* [Abstract](#abstract)

* [Introduction](#introduction)

* [Requirements](#requirements)

* [LINUX Administration](#linux-administration)

* [User Management](#user-management)

* [Share Management](#share-management)

* [GitLab Administration](#gitLab-administration)

* [Git Client](#git-client)

* [Summary](#summary)

## Abstract
													
This section describes install, configuration and administration of the development server for the lab.


## Introduction	

On our daily work it is necessary to exchange documents internally and also externally with students. A central source code management system for the produced code is a must for our daily development. Also a documentation system for projects are necessary. Last but not least the system should be cost-efficient.

## Requirements

Based on the requirements we decided as follows:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444408-797ddc16-ae9c-11e7-90f0-c51a8d1e9188.png)   
_Altium designer output for the flying PCB design_

For the windows share SAMBA is used. Two shares docintern and docextern was created to save our documents and works. Docintern is the storage for internal EAL documents. Docextern is for the document storage for studends and project members for the EAL lab. For convenience the docintern has a link to the docextern directory.

## LINUX Administration

For easier administration of the server webmin is used:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444415-7d235382-ae9c-11e7-8d33-2d2a2a852f24.png)   
_Altium designer output for the flying PCB design_

## User Management

At first users are maintained in the in System -$>$ Users and Groups area:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444420-80bbd0fa-ae9c-11e7-92b6-a2ca5f59e5f8.PNG)   
_Altium designer output for the flying PCB design_

For the lab only two groups, lab and extern, are necessary. Depend on this group the shares docintern and docextern are created. The name of the user is the name that the MCI IT administration has created:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444443-88431414-ae9c-11e7-8fee-69ba77fedda4.PNG)   
_Altium designer output for the flying PCB design_

If the user has no MCI account the MCI4ME account name without the domain part is used:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444452-8cdd5d22-ae9c-11e7-8ce7-ae959caf37c4.png)   
_Altium designer output for the flying PCB design_

## Share Management

To create and administer SAMBA share for windows section Servers $->$ Samba Windows File Sharing is used:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444459-90ee59ac-ae9c-11e7-8f1c-b449116aafca.png)   
_Altium designer output for the flying PCB design_

For SAMBA special users and roles are necessary. To do this, it is necessary to convert the Linux user into a samba user. This is done via the webmin conversion tool. It will be found at  SAMBA share for windows section Servers $->$ Samba Windows $->$ Convert Users:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444460-92528a84-ae9c-11e7-808b-94aa3264ace5.png)   
_Altium designer output for the flying PCB design_

## GitLab Administration

GIT is the standard Source Code Management System(SCM) right now. But GIT alone is not efficient in a server environment. Therefore SCM servers with a included WIKI, user and project administration are necessary. GitLab is such a system who can do all this requirement. After installation you have to login into the SCM system:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444465-964c9af8-ae9c-11e7-9e2c-526b93fc496f.png)   
_Altium designer output for the flying PCB design_

After login to the SCM with your username or your e-mail address you get your dashboard:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444468-977d24f6-ae9c-11e7-8d7a-ba3f494960c2.png)   
_Altium designer output for the flying PCB design_

For administration you have to login as root user. Then select the admin area button (top right the gears).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444480-9da5bb90-ae9c-11e7-9f7e-109d8b76a8ae.png)   
_Altium designer output for the flying PCB design_

In this area it is possible to administer user and project. To add a new user push the New User button. After then following page opens.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444486-a0b8d47a-ae9c-11e7-81a6-1a9907075418.png)   
_Altium designer output for the flying PCB design_

To add a new project to the repository push the New Project button. next figure is then opened.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444489-a291d918-ae9c-11e7-9ea2-12074f141889.png)   
_Altium designer output for the flying PCB design_

Here you can decide if this project is private, internal or public. Also to which group this project is belonging to.

## Git Client

To Checkout and Commit changes to the GIT Repository the GIT command line can be uses or the TortoiseGit with Windows Explorer integration can be used. For convenience operation with the GIT Server TortoiseGit is recommended. At first you have to install Git for Windows (https://git-for-windows.github.io/). After then you can install TortoiseGit (https://tortoisegit.org/download/). After then you can connect to the GIT Repository and download a clone of the project.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444489-a291d918-ae9c-11e7-9ea2-12074f141889.png)   
_Altium designer output for the flying PCB design_

## Summary

The server SEAL01 is ready for production work. Next steps are the using of GIT Server with real data.

A backup procedure needs to be implemented.





