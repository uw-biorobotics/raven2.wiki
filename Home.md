# Welcome to the raven2 wiki!

**Table of Contents**

- [What is Raven](## What is Raven)
- [Credit / Citation](#credit--citation)
- [Links](#links)
  - [Community](#community)
  - [Software](#software)
- [Updates](#updates)
  - [Firmware](#firmware)
  - [Software](#software-1)
- [Acknowledgments](#acknowledgments)

## What is Raven ![Raven in an Office](https://github.com/uw-biorobotics/raven2/blob/master/raven_in_office2006x250.jpg)

Raven and Raven II are robotic systems developed to aid research in [Surgical Robotics](https://en.wikipedia.org/wiki/Robot-assisted_surgery).    
Raven's design was developed for endoscopic surgery in which long slender tools are used to access inside the body
with small incisions and minimal scars.  Intuitive Surgical Inc has commercialized an endoscopic surgical robot with great success in hospitals worldwide.  The Raven system however is more friendly to researchers as it is lower cost, and has completely open source software.


## History and Milestones

Raven was developed by Prof. Blake Hannaford and Prof. Jacob Rosen at the Biorobotics Lab of the [University of Washington](https://en.wikipedia.org/wiki/University_of_Washington). 
* Raven began in about 2001 with submission of a proposal from the [University of Washington](https://en.wikipedia.org/wiki/University_of_Washington) 
to the [US Army Medical Research and Materiel Command](https://en.wikipedia.org/wiki/United_States_Army_Medical_Research_and_Materiel_Command) for funding. 
* Work began in early 2002
* 2005: Field demonstrations in Desert (US Army Sponsored HAPSMRT project).

![Raven Desert Experiment](https://github.com/uw-biorobotics/raven2/blob/master/Hap_Pano_wiki.jpg)

* 2006: Underwater Habitat Field Experiment ([Project Neemo](https://en.wikipedia.org/wiki/NEEMO)

![Raven Underwater Experiment](https://github.com/uw-biorobotics/raven2/blob/master/DiverPeekNeemo_wiki.jpg)

* 2010: UW Began a project supported by the US National Science Foundation to build 8 Raven-II systems for 
US-based researchers.   

![Raven-II build at UCSC](https://github.com/uw-biorobotics/raven2/blob/master/RavenII_Instruments_wiki.jpg)

* 2011: Raven-II Software was integrated with the [the Robot Operating System "ROS"](https://en.wikipedia.org/wiki/Robot_Operating_System)

* 2012: the University of Washington spun out Applied Dexterity to manufacture, sell, and support the Raven-II. 

* 2013: Raven II played a role in the movie [Ender's Game](https://en.wikipedia.org/wiki/Ender%27s_Game_(film))
(see minute 58).

* 2016: Raven II played a role in the short lived NBC series [Heartbeat](https://en.wikipedia.org/wiki/Heartbeat_(2016_TV_series))

* 2016: University of Washington and Johns Hopkins University began a NSF-funded project to improve the Raven software base and to unify its API with [daVinci Research Kit](http://research.intusurg.com/dvrkwiki/index.php?title=Main_Page).



## Funders

* [US Army Medical Research and Materiel Command](https://en.wikipedia.org/wiki/United_States_Army_Medical_Research_and_Materiel_Command) (Raven-I)
* [US National Science Foundation](https://en.wikipedia.org/wiki/National_Science_Foundation) (Raven-II)


## Specifications  (Kyle)

The 120 mm wide base is narrow enough to support two Raven IIs mounted on either side of the surgery site, allowing for a total of up to four Raven II arms to be applied to a single surgical field. The Raven II system is compatible with a host of surgical tools, including a grasper designed by Manuel Moreyra (U.S. Patent #6 969 385). The grasper has 4 degrees of freedom (wrist roll, wrist yaw, and finger pitch times two fingers) and is 10 mm in diameter.

The key features of the Raven system are as follows.
1. Two seven-axis spherical manipulators with a remote motion center and 10-mm wristed instruments with compact drive mechanisms and interchangeable instruments.
2. Open hardware interfaces.
3. 1000-Hz real-time control software distributed under the LGPL license.
4. PLC-based safety processor for robust experimental (but not clinical) use.
5. Integration with the ROS open source robotic control library for easy interfacing with robotics software and programming models.
6. Open TCP/IP interface between the user interface and robot, logging, and access to all control signals.
7. A community of research groups using the Raven.

## Software   (Melody)
The Raven II software is completely open source and can be found on the uw-biorobotics [gitHub page](https://github.com/uw-biorobotics/raven2). For more understanding of the code hierarchy, there is a [Doxygen page](http://astro.ee.washington.edu/raven2docs/) of Raven II software documentations. Several essential files in the Raven II software are drafted as comprehensible flowcharts, which can be found [here](https://drive.google.com/drive/folders/0B6MKY4JFyoCobDhDUGc0b1lhNGc?usp=sharing).

Recently, we also developed a [coding style guide](https://github.com/uw-biorobotics/raven2/tree/master/code_style) for future implementations or extended software working with Raven II. Although most of the Raven code was developed before determining a style guide and therefore are not entirely congruent with the guidlines specified in this repository, we now advise all new files follow the conventions. And updating the old files is a work in progress.

The Raven II software is constantly updating for new features and bug fixes, the lastest software release was 16.10. All users from the Raven Community should get a notification email from  Andrew Lewis from Applied Dexterity once there is a new release, and will be able to download the most current code from the [gitHub page](https://github.com/uw-biorobotics/raven2). Finally, the [RAVEN User guide](https://docs.google.com/document/d/1_21dWhSnXXl0f1e8hjI8vc1neqhOySVY7MGV3GLBImw/edit?usp=sharing) is an instruction for using, maintaining, and troubleshooting the Raven robotic system. 

## Research Community  (Yangming)
As one of the most popular robotic surgery research platform, Raven robots dwell in 18 institutes now, and 2 more are joinning in spring 2018.
The 18 Raven sites are:
* [BioRobotics Laboratory](http://brl.ee.washington.edu/) (PI: [Blake Hannaford](http://www.ee.washington.edu/people/blake-hannaford/)) – University of Washington, Seattle, WA
* Bionics Lab (PI: Jacob Rosen) – University of California Los Angeles
* Harvard Biorobotics Lab (PI:  Robert D. Howe) – Harvard University
* Computational Interaction and Robotics Lab (PI: Gregory D. Hager,) – Johns Hopkins University
* Robotics and Mechatronics Lab (PI: Shane Farritor?) – University of Nebraska
* Center for Advanced Surgical and Interventional Technology (CASIT) – University of California Los Angeles
* Berkeley Laboratory for Automation Science and Engineering (PI: Ken Goldberg) – University of California Berkeley
* CHARM: Collaborative Haptics and Robotics in Medicine (PI: Allison Okamura) – Stanford University
* Laboratory of Informatics, Robotics, and Microelectronics – University of Montpellier, France
* Robotics Laboratory (PI: Zhihua Qu?) – University of Central Florida
* CSTAR: Canadian Surgical Technologies and Advanced Robotics (PI: R.V. Patel) – University of Western Ontario
* Center for Bionics – Korea Institute of Science and Technology
* Hamlyn Centre for Robotic Surgery (PI: Guang-Zhong Yang) – Imperial College London
* Biomedical Robotics Lab (PI: Ilana Nisky) – Ben Gurion University
* Cognitive and Applied Robotics (CARO) group – Maersk Mc-Kinney Moller Institute – University of Southern Denmark 
* Center for Robotics and Intelligent Machines (CRIM) (PI: Yuan Jiahu) – Chongqing Institute for Green and Intelligent Technology
* Coordinated Science Lab (CSL) – University of Illinois Urbana-Champaign
* WWAMI Institute for Simulation in Healthcare (WISH) –  University of Washington Medical School

## Commercialization

In 2012, Patents and intellectual property for Raven and Raven-II were licensed to a newly formed spin-out company,
Applied Dexterity Inc,  by the University of Washington.

## Publications  (Yibo)

## External Links
* [University of Washington Biorobotics Lab](http://brl.ee.washington.edu)
* [Applied Dexterity Inc.](http://Applieddexterity.com)
* [dVRK](http://research.intusurg.com/dvrkwiki/index.php?title=Main_Page)