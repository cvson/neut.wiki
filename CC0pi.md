## for technical note
* remember to use **svn update**, before modify or commit anything
* text to write in physics_cc0pi.tex, physics_ccqe.tex and physics_mec.tex
## Including CCQE, MEC. Sometime it called 1p1h, 2p2h
* for NEUT 5.4.0 install https://www.dropbox.com/s/sz14rsviwq7w2c4/howto_install_neut_5.4.0_new.txt?dl=0 
* Card file in https://github.com/cvson/neut/tree/master/cards/common 
* Standard alone script in https://github.com/cvson/neut/tree/master/scripts/standalone
  *   CCQE make_histos_standalone_neut540_ccqe.cc
  *   CC0pi (include CCQE + 2p2h or MEC) make_histos_standalone_neut540_cc0pi.cc
* Feature to check
  *   Lepton/proton kinematics (scattering angle, momentum)
  *   Transfer momentum, q2
  
* Run script like root -b -q 'script.cc("input.root","output.root")'
## To-do list:
* check Paul blocking effect, NEUT-PAUL 1 option (it means off)
* Check if the below cards work for neut 5.3.6
  *   neut_5.4.0_600MeV_C_CCQE_MDLQE402.card : spectral function
  *   neut_5.4.0_600MeV_C_CCQE_MDLQE02.card : fermi gas
* Fraction of 2p2h in total CC0pi
* **p-theta phase space?** backward muon?
* **No. of Protons and its total energy**
  *  This depends on FSI as well
* Only one model for MEC? check two options, with table or Tensor NEUT-MDL2P2H
````
CNEUT-MDL2P2H
C        2p2h implementation
C		1 : Table
C		2 : Hadronic tensor
````
* Data-MC comparison? --> later

## CCQE
### for fixed 600MeV neutrino 
* neut_5.4.0_600MeV_C_CCQE.card : with Nieve 1p1h model
* neut_5.4.0_600MeV_C_CCQE_MDLQE402.card : spectral function
* neut_5.4.0_600MeV_C_CCQE_MDLQE02.card : fermi gas

### for T2K off-axis 
* neut_5.4.0_nd5_C_CCQE.card : with Niew 1p1h model
* neut_5.4.0_nd5_C_CCQE_MDLQE402.card : spectral function
* neut_5.4.0_nd5_C_CCQE_MDLQE402.card : fermi gas

## CC0pi
* neut_5.4.0_600MeV_C_CC0pi.card
* neut_5.4.0_600MeV_C_CC0pi_MDLQE402.card
* neut_5.4.0_600MeV_C_CC0pi_MDLQE02.card

## Mode codes
    C NEUT-MDLQE
    C
    C   CC Quasi-elastic / NC elastic model selection
    C        ( Not all the combinations are supported )
    C
    C        Simple Fermi-Gas mdels
    C         xxx1 : Smith-Moniz with dipole 
    C         xxx2 : Smith-Moniz with BBBA05
    C         xxx3 : Smith-Moniz with BBBA07
    C
    C         xx0x : NCEL cross-section scaling to CCQE
    C         xx1x : NCEL cross-section scaling to Spectrum func. with Dipole
    C         xx2x : NCEL cross-section scaling to Spectrum func. with BBBA05
    C         xx3x : NCEL cross-section scaling to Spectrum func. with BBBA07
    C
    C        Transverse enhancement ( only for partial ) 
    C         x1xx : CCQE with Transverse enhancement ( Bodek et al. )
    C
    C        Spectral functions ( CC & NC )
    C         x4xx : Spectral function model ( Ankowski et al. )
    C         x6xx : TEM spectral function
    C         x7xx : Effective spectral function
    C
    C        RPA correcton on/off
    C         1xxx : RPA correction ( Nieves et al. )
    C                
    C        Nieves 1p1h model 
    C         2XxX : Nieves 1p1h ( X digits are ignored for now )
    C
    C NEUT-MAQE 
    C   CCQE Axial Mass 
    C      For Smith-Moniz, set 1.01, 1.05, 1.11, 1.21{default}, or 1.31
    C      For Nieves 1p1h, set 1.05 ( suggested value ) or 1.21.
    C      

    NEUT-MDLQE 2002
    NEUT-MAQE 1.05

## MEC & particle ID
* To check nucleon   
     
      if (( ip != 2212 ) && ( ip != 2112 ) && ( ip != 3122 ) &&
	  ( ip != 2224 ) && ( ip != 2114 ) && ( ip != 1114 )){
	cout << "IP is not nucleon " << ip << endl;
	return -1;
        }

* For MEC, Mode =2