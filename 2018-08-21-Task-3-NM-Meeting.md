# Contents

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Contents](#contents)
- [Task 3 Coordination Meeting](#task-3-coordination-meeting)
	- [Agenda](#agenda)
	- [Minutes](#minutes)
		- [Network simulation issue](#network-simulation-issue)
		- [Implementation of uesgraphs](#implementation-of-uesgraphs)
		- [Comparison of IBPSA pipe model with other models](#comparison-of-ibpsa-pipe-model-with-other-models)
		- [Suggest free presentations](#suggest-free-presentations)
		- [Update on other activities](#update-on-other-activities)
		- [Action points](#action-points)

<!-- /TOC -->

# Task 3 Coordination Meeting

Date: August 21, 2018, 2pm Brussels time (UTC+2)

## Agenda

- Network simulation with error
- Implementation of UESgraphs
- Comparison of network model IBPSA pipe/splitters
- Suggest free presentations
- Update on other activities

## Minutes

**Present:** Felix Bünning, Konstantin Filonenko, Annelies Vandermeulen, Bram van der Heijde, Yauheni Kachalouski

### Network simulation issue
- Temperatures drop below zero because of fixed deltaT
	- Increase leakage flow (this works, simulation succeeds)
- AddPowerToMedium: probably not a solution here

### Implementation of uesgraphs
- Short discussion; package looks really useful for visualisation
- To check: can we use it to automatize generation of modelica code?

### Comparison of IBPSA pipe model with other models
- Comparison IBPSA/Splitter: will be elaborated further
- Felix presents results IBPSA/dynamic pipe model
	- Automatic generation of network design parameters in csv, which can be read in modelica automatically
	- Testing same solver, varying tolerance: the heat input required varies rather strongly. Heat losses are 2 orders of magnitude lower and vary less relatively.
		- Could be an issue with the MSL integrator block? Will be checked further

### Suggest free presentations
Suggestions can be sent to Dirk Saelens directly.

- Results of simulations within WP3
- Konstantin: heat pump model validation?
- Felix: heat load forecasting using neural networks, using modelica to check results

### Update on other activities
- Building Systems Conference 2019: Dirk will submit abstract for WP3
- Konstantin is also preparing an abstract

### Action points
- Feel free to send in more suggestions for free presentations for Paris meeting
	- Bram, Felix, Konstantin will be present, Yauheni not sure yet, others??? 
- Gather results of simulation exercise in a short presentation for the next WP3 coordination meeting (but Felix and Bram will not be there)
