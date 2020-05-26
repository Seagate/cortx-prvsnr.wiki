<!---

Please use the following template:

# Sprint-<number>
 
## Sprint dates: YYYY-MM-DD - YYYY-MM-DD

## Phase: *Planning*
### Meeting date: YYYY-MM-DD
### Quorum:
* <person-1>
* <person-2>

## Risks: 
* <list risks here> 

## Pre-reqs/assumptions: 
* 20%-30% buffer
* 80% cap <- less 20%-30%

## Goal-<number>: 
<goal statement here>
* <supporting detail <number> >
  * <extra note>


## Comments and Notes: 
### <comment/note-number>: 
<comment/note description>: 
* <supporting details> 

---
## Phase: *Exit review*
### Meeting date: YYYY-MM-DD
### Quorum: <list>

-->

# Sprint-1
 
## Sprint dates: 2020-05-25 - 2020-06-12

## Phase: *Planning*
### Meeting date: 2020-05-26
### Quorum:
* Ivan P
* Yash 
* Pritam
* Anjali
* Priyank
* Andrey K
* Visuvasaraj
* Sradhanand

## Risks: 
* M5 may require interruption of the sprint 

## Pre-reqs/assumptions: 
* 20%-30% buffer
* 80% cap <- less 20%-30%

## Goal-1: Auto-deploy on VM (single-click deployment) - tested by Prov team
* single node only
* salt refactoring effort
  * cluster.sls should be internal to Prov
  * custom Salt grains

## Goal-2: Improving UX of Prov - custom grains (HA) - demo of simple UX usage

## Comments and Notes: 
### User Experience-1: 
HA salt custom grain [EOS-8510](https://jts.seagate.com/browse/EOS-8510): 
* use case: software updates
* use case: node replacement
* idea: health check of the HA 

### User Experience-2: 
Exploratory work related to cluster.sls [EOS-8511](https://jts.seagate.com/browse/EOS-8511):
* bare min for single-node deployment
* how can we automate it using custom grains

---
## Phase: *Exit review*
### Meeting date: YYYY-MM-DD
### Quorum: <list>

