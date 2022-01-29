
# <img align="left" src="https://github.com/austinmacmath/EMPTI/blob/master/public/images/favicon.ico" width="100px" height="100px" alt="EMPTI"> What is EMPTI?


EMPTI (EMail Predictive Text Imitator) is a proof of concept platform used to measure and detect automation bias in the context of text based communication. The platform is implemented as two sets of web based mock email clients augmented with predictive text capabilities, followed by survey questions. Examples of the different sets are shown in Figure 1 and Figure 2 below. As experiment participants work through both of these sets, researchers are able to measure the differences in human behavior and gather data through key logging, embedded questionnaires and surveys. In addition, EMPTI provides the framework for researchers to [modify](https://github.com/austinmacmath/EMPTI/wiki/Modification) the two conditions and survey questions for their own needs.  

| <img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/email_0.png" width="450px" height="500px" alt="email_0"> | <img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/email_1.png" width="415px" height="500px" alt="email_1"> |
|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| <p align="center">**Figure 1:** This set of email clients is stripped of most stylistic elements.</p>                                                                                                                                | <p align="center">**Figure 2:** This set of email clients is stylized to look modern and mimic the Gmail client.</p>                                                                                                                                |

### Contributors
* [Austin Mac](mailto:austinmac@ucsb.edu)
* [Kylie Delaney](mailto:kyliedelaney@ucsb.edu)
* [Kristy Hamilton](mailto:kristyhamilton@ucsb.edu)
* [Laurent Wang](mailto:Hwang02@ucsb.edu)

_Author_: Austin Mac is the primary author of this wiki, and all technical questions and questions about the wiki can be directed to austinmac@ucsb.edu or austinrmac@gmail.com. All other contributors are listed in alphabetical order. 

# How Does EMPTI Work?
EMPTI is a web application, and is deployed online by the researcher. Using a web browser (Google Chrome recommended), participants are able to access EMPTI through a common URL provided by the researcher. Multiple participants are able to access EMPTI concurrently through this common URL. As each participant progresses through EMPTI, they are automatically assigned a unique ID which is is tied to them for the duration of the experiment. All user behavior data and survey data collected during the experiment is associated with this ID for storage and analysis.

# About this Wiki
This wiki is intended to provide a technical overview of EMPTI in order to assist researchers in navigating the platform and modifying it to fit their own needs. This wiki describes EMPTI's [architecture](https://github.com/austinmacmath/EMPTI/wiki/Architecture) and file organization, how to set up EMPTI for [development](https://github.com/austinmacmath/EMPTI/wiki/Development-Setup), possible [modifications](https://github.com/austinmacmath/EMPTI/wiki/Modification), and how to quickly [spin up an instance](https://github.com/austinmacmath/EMPTI/wiki/Local-Quickstart) of EMPTI to test existing features.

The term **participant** describes a user of EMPTI who's behaviors are being studied and recorded. **Researcher** describes a person who is conducting the experiment and studying how others interact with EMPTI.

The format of this wiki is inspired by [Platform for Online Group Studies (POGS) User Manual](https://github.com/CCI-MIT/POGS/wiki/Platform-for-Online-Group-Studies-%28POGS%29-User-Manual).