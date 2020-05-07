# Contents

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Contents](#contents)
- [Task 3 Coordination Meeting](#task-3-coordination-meeting)
	- [Agenda](#agenda)
	- [Meeting information](#meeting-information)
	- [Minutes](#minutes)
- [Building modelling subgroup meeting](#building-modelling-subgroup-meeting)
	- [Agenda](#agenda)
	- [Meeting information](#meeting-information)
	- [Minutes](#minutes)
- [Network modelling subgroup meeting](#network-modelling-subgroup-meeting)
	- [Agenda](#agenda)
	- [Meeting information](#meeting-information)
	- [Minutes](#minutes)
<!-- /TOC -->

# Task 3 Coordination Meeting

Date: May 7, 2020, 5pm Brussels time (CET)

## Agenda
* Presentation of Tao
* Current status
    * Building models
    * Network models
    * Results
        * Slides for every meeting
        * Common exercise definition?
        * Error calculation by Hicham
        * Where to store results?
* Next steps

## Meeting information
**This meeting will take place via ZOOM instead of via Skype for business.**

The details to connect to the ZOOM meeting:
Michael Mans lädt Sie zu einem geplanten Zoom-Meeting ein. Zoom-Meeting beitreten: 

https://rwth.zoom.us/j/91726956772?pwd=MXU3Y3dyV0FWcG1ISk9ZZ0pZMmJZQT09 

Meeting-ID: 917 2695 6772 

Passwort: 027674 


If there is something going wrong with the ZOOM meeting, there is still Skype for business as a back-up. Please, find below the details to connect there. **This is only in case ZOOM would not work out.**

* [Join Skype Meeting](https://meet.kuleuven.be/ina.dejaeger/K57ZLZ1H)      
* Trouble Joining? [Try Skype Web App](https://meet.kuleuven.be/ina.dejaeger/K57ZLZ1H?sl=1)
* Join by phone
   * +3216379898 (Heverlee)                   Dutch (Netherlands)
   * +3216379897 (Heverlee)                   English (United States)  
* [Find a local number](https://lyncdialin.kuleuven.be/)
* Conference ID: 68088916

## Minutes
**Present:** Dirk Saelens, Ina De Jaeger (notes), Michael Mans, Tao Yang, Alessandro Maccarini, Arash Erfani, Hicham Johra, Jessica Stershic, Konstantin Filonenko, Lien De Backer, Tohid Jafarinejad, Wangda Zuo, Yingli Lou

**Excused:** Enora Garreau

### Presentation by Tao Yang
* A university teaching building - OU44
    * Calibrated building model in Buildings library
        * Calibration > updated model (which is then used to quantify different energy flows)
    * Validated model of PCM-based ventilation cooling system (compared to measurements)
* How can it contribute to WP3.1? 
    * Proposal for common exercise (buildings)
         * Replace zone model + radiator by the DESTEST building model
         * Tune HVAC settings to fit each of the DESTEST demand curves
         * Report heating and cooling demand
    * Proposal for common exercise (network)
* Questions
    * Alessandro: can the PCM model be shared? > The paper is not yet published, therefore can only be shared as FMU not as full Modelica model
    * Dirk: what were the initial model assumptions?  
    * Dirk: the temperature goes down relatively quickly and to quite a substantial amount (21 degC to 15 degC or 10 degC), how come? It's a relatively new building. They assume that there is no heating at all during the weekends. That might not be a realistic assumption. It's manual calibration to match the measurements (electrical consumption of HVAC system).
    * Arash: Tzone: in the beginning, it seems like a thermostat and the zone temperature reaches 21 degC, however, at the end of the month, it doesn't reach 21 degC anymore (it's strange that it doesn't reach 21 degC, maybe due to a lack of power, but graph at the bottom shows that not the maximum power is used)
    * Hicham: how is the PCM model defined? A hysteresis curve is modeled (the actual latent heat is calculated when the material is solidifying)
* Dirk: let's discuss about the proposed common exercises
    * Reliable interface between networks and buildings > interesting, would allow other buildings into an existing DESTEST network environment
    * Define DESTEST standards for HVAC models > it is a good idea (see how degree of complexity, ... are important), but could be a part of WP1.1
        * Why would you implement it in a DESTEST? Konstantin: the proposal originates from the first proposal (how much impact have the HVAC parameters on the building models?)
    * How can we assess different kind of controllers? Tuning the models to add controllers. 


## Doodles for next meetings
- Coordination meeting: here
- Buildings meeting: here
- Networks meeting: here





# Building modelling subgroup meeting

Date:

## Agenda

## Meeting information

## Minutes

Present:
Excused:


# Network modelling subgroup meeting

Date:

## Agenda

## Meeting information

## Minutes
**Present:**
**Excused:**

