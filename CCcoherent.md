## for technical note
* remember to use svn update, before modify or commit anything
* text to write in physics_coh.tex

## CCCoherence
* ~~Two model, RS and BG with on-axis (nd2) and off-axis (nd5) with neut 5.4.0~~
* ~~Check if cross section depends on nuclear model?~~
  *  No problem, expected
* check if RS changing between different version?
 
## Code to change

        NEUT-COHEPI
        Coherent pion model 
        0 : Rein & Sehgal
        1 : Kartavtsev et al. ( total cross-section scaling )
        2 : Berger & Sehgal