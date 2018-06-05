# Task 3 Coordination Meeting

Date: July 3, 2018, 5pm Brussels time (UTC+2)

<!-- TOC depthFrom:1 depthTo:3 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Task 3 Coordination Meeting](#task-3-coordination-meeting)
	- [Agenda](#agenda)
	- [Meeting information](#meeting-information)
	- [Minutes](#minutes)
		- [Doodles for next meetings](#doodles-for-next-meetings)
- [Network modelling subgroup meeting](#network-modelling-subgroup-meeting)
	- [Agenda](#agenda)
	- [Meeting information](#meeting-information)
	- [Minutes](#minutes)
		- [Present](#present)
		- [Boundary conditions and assumptions in network model](#boundary-conditions-and-assumptions-in-network-model)
		- [Goal of the network modelling](#goal-of-the-network-modelling)
		- [KPI’s](#kpis)
		- [Next steps](#next-steps)
		- [Varia](#varia)
- [Building modelling subgroup meeting](#building-modelling-subgroup-meeting)
	- [Agenda](#agenda)
	- [Meeting information](#meeting-information)
	- [Minutes](#minutes)

<!-- /TOC -->
## Agenda

* Progress of Building modelling subgroup
* Progress of Network modelling subgroup
* Discuss links and needed steps
* ...


## Meeting information

* [Join Skype Meeting](https://meet.kuleuven.be/bram.vanderheijde/521L40HK)      
* Trouble Joining? [Try Skype Web App](https://meet.kuleuven.be/bram.vanderheijde/521L40HK?sl=1)
* Join by phone
   * +3216379898 (Heverlee)                   Dutch (Netherlands)
   * +3216379897 (Heverlee)                   English (United States)  
* [Find a local number](https://lyncdialin.kuleuven.be/)
* Conference ID: 5742377


## Minutes

...

### Doodles for next meetings


# Network modelling subgroup meeting

## Agenda
* Boundary conditions and assumptions
* Key Performance Indicators
* Division of work

## Meeting information

* [Join Skype Meeting](https://meet.kuleuven.be/bram.vanderheijde/MC4BPBG6)      
* Trouble Joining? [Try Skype Web App](https://meet.kuleuven.be/bram.vanderheijde/MC4BPBG6?sl=1)
* Join by phone
   * +3216379898 (Heverlee)                   Dutch (Netherlands)
   * +3216379897 (Heverlee)                   English (United States)  
* [Find a local number](https://lyncdialin.kuleuven.be/)
* Conference ID: 297816

## Minutes

IBPSA WP3: Network modelling
Meeting minutes – 5/06/2018

### Present
Konstantin Filonenco, Felix Bünning, Michael Mans, Annelies Vandermeulen (notes), Bram van der Heijde

### Boundary conditions and assumptions in network model
- Pumps
	- Decentralized pumps at first
	- Valves and centralized pumps added in a later stage
	- Bypass valves: functionality can be added to control of decentralized pumps, so they’ll be left out for now
- Control
	- Constant temperature difference across substation (20 K)
- Network temperatures
	- One case for now: 50°C supply temperature
- Pressure drops
	- Start with zero
- Ambient temperature
	- Used to model pipe heat losses
	- Pipes are underground, so constant temperature is a good assumption (12°C)
	- Add ground model later on (Kusuda)
- Heat generation
	- Ideal heat source

### Goal of the network modelling
- Comparing different control strategies
	- Using different pipe models? No, presently everyone is planning to use IBPSA models
	- Creating basic models on which we all agree to include in IBPSA library, different models can be added later on

### KPI’s
- Heat injection
- Heat losses
- (Pumping power)
- (Total water mass passing through the heat generation)
- (Network temperatures)
- (Substation performance)

### Next steps
- Making network model
- Split in two parts:
	- Network side: Felix, Michael, (Konstantin)
	- Consumer/control side: Bram, Annelies
- Coordination through Github, no meeting planned until coordination meeting unless something interesting pops up

### Varia
- Use Marcus Fuch’s open-source code
- Contribution to WP1: development of substation models?





# Building modelling subgroup meeting

## Agenda
* Different modelling approaches for the building models
* Next steps in the building model
* ...

## Meeting information

* [Join Skype Meeting](https://meet.kuleuven.be/ina.dejaeger/7L0Y3Z5R)      
* Trouble Joining? [Try Skype Web App](https://meet.kuleuven.be/ina.dejaeger/7L0Y3Z5R?sl=1)
* Join by phone
   * +3216379898 (Heverlee)                   Dutch (Netherlands)
   * +3216379897 (Heverlee)                   English (United States)  
* [Find a local number](https://lyncdialin.kuleuven.be/)
* Conference ID: 5935788

## Minutes
