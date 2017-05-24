### NEUT code structure in src/
* /crsdat XS tables (splines) for CCQE, CC1pi, 2p-2h, Nieves npnh,... 
* /gcalor GEANT-CALOR Interface (Nucleon-meson transport code) 
* /kamflux Kamioka flux
* /mec code for 2p-2h effects
* /neutclass definition of NEUT classes (what’s in the output file, how is it filled)
* /neutcore core of NEUT, where you implement the models of neutrino interaction (diff XS)
* /neutgeom ND280 interface (optional) - compute events rate with ND280 geometry
* /neutsmpl Build application to generate the events ( call functions from neutcore )
* /neututils Playground (macros to help you implement the model, do tests)
* /nuccorspl ???
* /nuceff code for nuclear effects (pion absorptions, decays, gamma interactions,...) 
* /partnuck Irvine-Michigan-Brookhaven (IMB) kinematics code (for proton decay ???) 
* /pionsmpl pion scattering and photo-production code
* /radcorr scripts to take radiative corrections into account
* /reweight T2KReWeight interface (optional) - Set up the dials for a reweight using NEUT
* /skmcsvc Set up common functions (masses, random numbers, rdm position, rdm direction,...)
* /specfunc Code for spectral functions model
* /t2kflux_zbs SK interface (optional)
* /tauola code for tau lepton decays
* /zbsfns zebra functions (used by SK to generate events, old file format)