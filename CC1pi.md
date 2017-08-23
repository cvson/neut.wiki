## for technical note
* remember to use svn update, before modify or commit anything
* text to write in physics_cc1pi.tex

### Everything with CC1pi
* fraction of resonance is having more than 1pi
* ~~new kinematics like W2?~~
* **compare GS and RS** --> need to redo basicplotso
* **piless delta decay with GS 20%** --> need to redo basicplotso
* Fix 1pi peak in low momentum forward region peak from NEUT 5.3.5
  * observed change in CC1pi between NEUT 5.3.2 for both RS and BS
### Parameters to change
     C  Single Pion Production Model (IFF)
     C  0: Rein-Seghal Model
     C     Dependent on MASPI, BGSCL, NRTYPE
     C  1: Graczyk and Sobczyk (default)
     C     Dependent on MASPI, BGSCL, CA5
     C  Must generate single pion total xsec for given
     C    MASPI, BGSCL, CA5, NRTYPE
     
      NEUT-IFF 0
      
      C  CC1pi Axial Mass
      CNEUT-MASPI 0.95
      NEUT-MASPI 1.21
      C  Nonresonant background scaling
       CNEUT-BGSCL 1.3
       NEUT-BGSCL 1.0

      C  Rein-Seghal NRTYPE
      C  0: Electroproduction
      C  1: Neutrino-Production (default)
      NEUT-NRTYPE 1

    C  Graczyk and Sobczyk CA5(0) Parameter
    CNEUT-CA5 1.01

    C Resonant Pion-less Delta Decay (20% Default)
    C   IPILESSDCY: 1: on (default), 0: off
    C   RPILESSDCY: Fraction of 1pi events (0.2 default)
    C 
    NEUT-IPILESSDCY 1
    NEUT-RPILESSDCY 0.2

### Recent talks
* [Theory-NuINT17](https://meetings.triumf.ca/indico/event/6/session/13/contribution/107/material/slides/0.pdf)
* [T2K-NuINT17](https://meetings.triumf.ca/indico/event/6/session/13/contribution/108/material/slides/0.pdf)
* [MINERvA-NuINT17](https://meetings.triumf.ca/indico/event/6/session/14/contribution/109/material/slides/0.pdf)
* [NOvA-NuINT17](https://meetings.triumf.ca/indico/event/6/session/14/contribution/110/material/slides/0.pdf)
* [ArgoNEUT-NuINT17](https://meetings.triumf.ca/indico/event/6/session/14/contribution/111/material/slides/0.pdf)