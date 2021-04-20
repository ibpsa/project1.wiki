Meeting Report WP1.2 ‘Modelica library for MPC’

# **1. MEETING SUBJECT, DATE**

Subject:	WP1.2

Date:	19-04-2021

Location:	Skype for Business

Minutes taken by:	Lieve Helsen (KU Leuven)

# **2. PARTICIPANTS**
<img src="https://user-images.githubusercontent.com/22677958/115354157-9b369780-a1b9-11eb-8fd9-4dfdf9795213.png" width="480">

# **3. AGENDA and REPORT**

April 19
1.	Emulators
2.	BOPTEST trials
3.	BOPTEST journal paper
4.	Breakout sessions for next on-line IBPSA Project 1 Expert Meeting
5.	Further issues

## **Emulators**

### SDU emulator

1-year simulation in JModelica succeeded  (Tao). Documentation is ready, add unit testing for 2 week-periods (copy and adjust scripts from other emulators – action Dave), scenarios are defined. Dave points to documentation on the scenarios: scripts to find the day where the system need for heating is highest and where the system need for cooling is highest, also typical heating and cooling days, and a mixed day.

### Multi-zone hydronic residential test case (Valentin)

Dave progressed, controllability problem is solved (issue with priority of valves), documentation has been updated. Final revision and ready!

### BESTEST hydronic case with heat pump 

READY, will be updated when bug in weather file in IDEAS has been solved.

### Multi-zone office hybrid (simple)

Iago started working on his emulator again, updated documentation, to be checked whether there are problems with JModelica in yearly simulation.

### Multi-zone (5z) commercial air-based

Dave made progress, ready for review (by Filip) on BOPTEST branch

### Multi-zone commercial air-based

Yeonjin made progress, ready for review (by Konstantin), sent by email to google account

### Status:

<img src="https://user-images.githubusercontent.com/22677958/115355985-7cd19b80-a1bb-11eb-9d4d-1b0e4bc2b184.png" width="480">

<img src="https://user-images.githubusercontent.com/22677958/115356079-97a41000-a1bb-11eb-8580-cd4ae2bbdb77.png" width="480">

## **Reporting results from BOPTEST trials** 

Call to test BOPTEST as much as possible

## **Outline BOPTEST journal paper focusing on methods**

Authors have been contacted by Dave and outline can be found [here](https://docs.google.com/document/d/1a-faviZXIHm-uVkIzucHCD3GP3NuDvApw4SW81cR-MA/edit#).

<img src="https://user-images.githubusercontent.com/22677958/115356675-2b75dc00-a1bc-11eb-8712-50d2619106fe.png" width="480">

Good progress, 90% of content is in.
Javier continued testing on the BESTEST hydronic case with heat pump focusing on showcasing BOPTEST, not on the performance of the MPC used. Prediction horizon and control time step have been varied to compare control performances. Reviewed by Dave and Jan, working on a revised version. 
Dave wrote text on the BOPTEST, Sen reviewed and made good suggestions.
Another iteration and then the draft is ready for careful review. 


## **Expert meeting**

### Timing

May 7 & 12, 2021

### Breakout sessions

[here](https://docs.google.com/spreadsheets/d/1-1ghV84lgOqZivRmQN9-vQ6KzcyXTfeV7jtgbhPjsGM/edit#gid=421244930).

<img src="https://user-images.githubusercontent.com/22677958/115357307-cec6f100-a1bc-11eb-84bd-f797d506050f.png" width="480">

### Plenary sessions

1.	Adoption of Modelica

> a.	Roel: not a good timing to contribute and more related to MPC (instead of modelling).

> b.	Feedback from practitioners is indeed very useful.

2.	Discussion about continuation

> a.	SDU has Modelica modelling as a core strategy, support continuation, mainly as user.

> b.	Filip stresses that a critical mass is needed. Could we make the difference between developers and users more formal? Can be easily done by assigning a role to each person (developer/user), but keep them both in the same WP since their interaction is important.

> c.	Not easy for new people to take up a developer role since we progressed already to an advanced stage. So, having Modelica used by practitioners is important.

> d.	LBNL wants to continue.

> e.	More time needed to have real impact, otherwise big risk that everything ends.

> f.	Training material needed, extra WP in new project for translation towards practitioners?


## **Further issues**

1.	Progress needed in:

> a.	BOPTEST trials

2.	Outreach

> a.	VOLTRON (operating system to help implementation of building control): implements controller as an agent, they have agents for EnergyPlus simulation, they work on an agent to be coupled to BOPTEST

> b.	Igor Sartori (SINTEF) is engaged in IEA Annex 81 and is preparing an ERANET proposal on a competition focused on ML and data-driven analysis and control (2021-2023), competition in 2023, wants to use BOPTEST for this competition. A separate emulator will be developed for this competition (funded by industry). Prize: winning-controller will be implemented.







