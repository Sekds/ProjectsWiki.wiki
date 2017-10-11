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

Based on the requirements depends on section \ref{sec:intro} we decided as follows:

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

For the windows share SAMBA is used. Two shares docintern and docextern was created to save our documents and works. Docintern is the storage for internal EAL documents. Docextern is for the document storage for studends and project members for the EAL lab. For convenience the docintern has a link to the docextern directory.

## LINUX Administration

For easier administration of the server webmin is used (see Fig. \ref{fig:webmin}).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

## User Management

At first users are maintained in the in System -$>$ Users and Groups area (see Fig. \ref{fig:webmin}).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

For the lab only two groups, lab and extern, are necessary. Depend on this group the shares docintern and docextern are created. The name of the user is the name that the MCI IT administration has created (see Figure \ref{fig:internalUser} rostaerz).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

If the user has no MCI account the MCI4ME account name without the domain part is used (see Figure \ref{fig:externalUser} as6231).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

## Share Management

To create and administer SAMBA share for windows section Servers $->$ Samba Windows File Sharing is used (see Figure \ref{fig:windowsShare}).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

For SAMBA special users and roles are necessary. To do this, it is necessary to convert the Linux user into a samba user. This is done via the webmin conversion tool. It will be found at  SAMBA share for windows section Servers $->$ Samba Windows $->$ Convert Users (for detail see Figure \ref{fig:convertUser}).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

## GitLab Administration

GIT is the standard Source Code Management System(SCM) right now. But GIT alone is not efficient in a server environment. Therefore SCM servers with a included WIKI, user and project administration are necessary. GitLab is such a system who can do all this requirement. After installation you have to login into the SCM system (see Figure \ref{fig:gitlabLogin}).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

After login to the SCM with your username or your e-mail address you get your dashboard (see Figure \ref{fig:gitlabDashboard})

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

For administration you have to login as root user. Then select the admin area button (top right the gears).

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

In this area it is possible to administer user and project. To add a new user push the New User button. After then following page (Figure \ref{fig:gitlabUser}) opens.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

To add a new project to the repository push the New Project button. Figure \ref{fig:gitlabProject} is opened.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

Here you can decide if this project is private, internal or public. Also to which group this project is belonging to.

## Git Client

To Checkout and Commit changes to the GIT Repository the GIT command line can be uses or the TortoiseGit with Windows Explorer integration can be used. For convenience operation with the GIT Server TortoiseGit is recommended. At first you have to install Git for Windows (https://git-for-windows.github.io/). After then you can install TortoiseGit (https://tortoisegit.org/download/). After then you can connect to the GIT Repository (see Figure \ref{fig:tortoisegit}) and download a clone of the project.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

## Summary

The server SEAL01 is ready for production work. Next steps are the using of GIT Server with real data.

A backup procedure needs to be implemented.





