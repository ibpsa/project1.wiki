Meeting Report WP1.2 ‘Modelica library for MPC’

# **1. MEETING SUBJECT, DATE**

Subject:	WP1.2

Date:	12-07-2021

Location:	Teams

Minutes taken by:	Lieve Helsen (KU Leuven)

# **2. PARTICIPANTS**
<img src="https://user-images.githubusercontent.com/22677958/125412754-31f1c289-34e9-4e97-9f8e-f513994fad8d.png" width="480">

# **3. AGENDA and REPORT**

July 12
1.	Emulators
2.	BOPTEST workshop
3.	BOPTEST journal paper
4.	Forecast uncertainties 
5.	Further issues

## **Emulators**

### Multi-zone (5z) commercial air-based

Reviewed by Filip, comments are being processed by Dave.

### Multi-zone office hybrid (complex)

On hold (Filip).

### Single-zone commercial air-based

1st version ready by December 2021 (Dave). 

### Single-zone commercial hydronic 

Unit test error (pull request) discussed, debugging in process, now paused, get back in August/September, Dave tries to solve it in the meantime (Tao & Dave). 

### Multi-zone office hybrid (simple)

Compilation of envelope OK using PyFMI, with HVAC able to compile but very slow simulation due to large number of events. Trying to reduce the number of events now (Iago & Javier). Suggestion Filip: diving deeper into the source code might be a solution as well (back-tracing to find when the event exactly happens). Setting the solver for simulation needs to be handled in BOPTEST – assign a solver to each emulator (one of the settings) (Dave).

### Status:

<img src="https://user-images.githubusercontent.com/22677958/125414409-db82efc9-0f57-411a-a69b-f5d2b013bd95.png" width="480">

<img src="https://user-images.githubusercontent.com/22677958/115356079-97a41000-a1bb-11eb-8580-cd4ae2bbdb77.png" width="480">

## **BOPTEST workshop @ BS2021** 

[https://bs2021.org/workshops/#1](https://bs2021.org/workshops/#1)

Core team: Dave (on-line), Javier, Iago
If possible shift the workshop to the afternoon (more comfortable for Dave) – Action Lieve
Content

-	Cloud-based environment available (NREL), don’t need to install docker

-	BESTEST hydronic heat pump case will be used

-	Simple exercise during workshop (1 scenario)

-	Competition afterwards – follow-up exercise with the same building but different scenarios using their own controller

-	Add a more dynamic price profile to allow different controllers to differentiate

## **Outline BOPTEST journal paper focusing on methods**

Authors have been contacted by Dave and outline can be found [here](https://docs.google.com/document/d/1a-faviZXIHm-uVkIzucHCD3GP3NuDvApw4SW81cR-MA/edit#).

<img src="https://user-images.githubusercontent.com/22677958/115356675-2b75dc00-a1bc-11eb-8712-50d2619106fe.png" width="480">

Every author has reviewed and given comments. Final internal review is going on by Marina Sofos (original funder of BOPTEST). One final review will be done by Dave (including language). 

## **Forecast uncertainties**

Action Lieve: contact Laura to check the plan.

### Further issues

1.	BOPTEST trials paper – to be discussed in September
Expand on BOPTEST demonstration and use trials done within this WP. 
Community of users in acknowledgments or maybe as supplemental material (performance point linked to a user (voluntary))

2.	Where have we seen BOPTEST popping up?
Some BS2021 papers use BOPTEST

3.	Follow-up project
Dave is interested in continuing the BOPTEST work, looking for funding.
Connection is clear with WP1.1: a separate project that combines WP1.1 and WP1.2?
BOPTEST for districts in the future?
Include uncertainties?
Something similar to ASHRAE standard committees to maintain/update IBPSA Library and BOPTEST?
Moving in the direction of multiple smaller projects, Dave checks with Michael.
Umbrella is important, could be IBPSA, ASHRAE ... be part of a community.

4.	Keep track of versions of BOPTEST and the relation to updates of emulators! Clear way of working needed. Stick to 1 version.

Next meeting: September 10, 5 PM-6.30 PM (CET)





