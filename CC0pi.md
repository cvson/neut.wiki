## Including CCQE, MEC. Sometime it called 1p1h, 2p2h

## CCQE
* neut_5.4.0_600MeV_C_CCQE.card
* neut_5.4.0_600MeV_C_CCQE_MDLQE402.card
* neut_5.4.0_600MeV_C_CCQE_MDLQE02.card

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