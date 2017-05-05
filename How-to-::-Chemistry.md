These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).  
Referencing for the different models cited will be added in due time. 

# Chemistry modelling

---

## 1) Multi-species flow

### 1.1 The _chemDicts/_ folder
+ Within the _constant/_ directory, the _chemDicts/_ folder regroups default chemistry dictionaries. It is preferable not to modify the original files. Thus, a copy of the most appropriate _hTCReactions#name_ dictionary can be made into the _constant/_ folder.
+ The path to the _hTCReactions#name_ dictionary needs to be edited accordingly in _thermophysicalProperties_. This done with the entry _foamChemistryFile_ that can be defined as  
  _foamChemistryFile_     __*"$FOAM_CASE/constant/hTCReactions#name"*__;

Available _hTCReactions#name_ dictionaries are

| Chemistry dict name    | Reference
|:-------------:|:-------------:|
| _hTCReactionsEarth93_      |  Park _et al._, 1993 |
| _hTCReactionsMars74_      |  Evans, Schexnayder & Grose, 1974          |
| _hTCReactionsMars94_      |  Park _et al._, 1994           |
| _hTCReactionsDK_      |  Dunn & Kang, 1973          |
| _hTCReactionsES_      |  Evans & Schexnayder, 1980          |
| _hTCReactionsJ92_      |  Jachimowski, 1992           |
| _hTCReactionsJ92\_fwd_      |  Jachimowski, forward reactions only, 1992           |
| _hTCReactionsQK_      |  Quantum-Kinetics, Scanlon _et al._, 2015      |


### 1.2 Adding/deleting species   
+ In the _hTCReactions#name_ dictionary, edit the _species_ entry to 

*IN CONSTRUCTION*

+ In the _thermoDEM_ dictionary, uncomment all species listed in the _hTCReactions#name_ dictionary

<div class="paragraph"><p><br>
<br></p></div>

---

## 2) Non-reacting flow


<div class="paragraph"><p><br>
<br></p></div>

---

## 3) Chemically-reacting flow


<div class="paragraph"><p><br>
<br></p></div>

---



