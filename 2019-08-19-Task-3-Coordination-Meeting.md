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

Date: August 19, 2019, 1pm Brussels time (UTC+2)

## Agenda
 * Update on buildings subgroup 
    - 16 profiles - update Enora
    - office building?
    - insulation standards of single-family dwelling?
    - case report?
 * Update on network subgroup (Annelies)
 * Organisation of break-out sessions (Rome meeting)
 * Action points?

## Meeting information
* [Join Skype Meeting](https://meet.kuleuven.be/ina.dejaeger/8DL3SCQ1)      
* Trouble Joining? [Try Skype Web App](https://meet.kuleuven.be/ina.dejaeger/8DL3SCQ1?sl=1)
* Join by phone
   * +3216379898 (Heverlee)                   Dutch (Netherlands)
   * +3216379897 (Heverlee)                   English (United States)  
* [Find a local number](https://lyncdialin.kuleuven.be/)
* Conference ID: 1626805

## Minutes
**Present:** Dirk Saelens, Annelies Vandermeulen (notes), Michael Mans, Alessandro Maccarini, Enora Garreau, Ina De Jaeger (notes), Arash Erfani

**Excused:** Felix Bünning, Igor Sartori

### Buildings group
* Occupancy profiles
   * Enora: Differences between DIMOSIM and IDEAS are about 10-20% (similar to reference case)
   * Alessandro will have finished simulations in Rome
   * Guys from Norway: have to model occupants manually, so perhaps model one or two variations only?
* To discuss: variations on renovations
* Office building: 
   * will be modelled by Arash for Leuven
   * new version of TEASER coming: data format office building

TO DO
* Ina: send data format for 16 dwellings to building modelers, then make plots for Rome meeting

### Network group
* Annelies coupled the building to the network
   * Grey boxes in Modelica model are replaced by building models of Ina
   * Buildings have a PI controller (+ heating curve)
   * Only space heating for now
   * Problems:
      * For some solvers: energy into the pipe does not equal energy out of the pipe
      * Heat exchanger of Buildings library can act strangely
      * Speed up ! Simulation of buildings only takes 160 minutes, simulations of buildings + network takes 24 * 60 minutes > 9 times slower ! This originates from adding the network + controllers ?

TO DO
* Annelies: prepare some slides to start discussion in Rome

### Organisation of break-out sessions (Rome meeting)
* Find the agenda here:
  https://github.com/ibpsa/project1/wiki/2019-08-31-Expert-Meeting-Agenda
  https://docs.google.com/spreadsheets/d/1S1jtQodwOKbmPqJn3CjThKlGw2_KZ8TZJ2iGjhJsFvc/edit#gid=559501630
* First case report will be finalized in Rome


TO DO
* Felix & Ina: prepare 2-3 slides for plenary opening session and send to Dirk (ask input of others!)