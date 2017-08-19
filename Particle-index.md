Using ``PartInfo" to retrive information
* 0 is neutrino
* lepton: index = 3 if mec and =2 if others
* incoming nucleon 1: index = 1, except mode = 16 and 36
* incoming nucleon 2: index = 2, if mec
* outgoing nucleon 1: index = 3 if not mec, and 4 or 5 if mec (depend on nucleon energy )
* outgoing nucleon 2: for mec only index = 5 or 4 depends on nucleon energy


### check if neutrino beam or not
     ip = (nvect->PartInfo(0))->fPID;
     if (( ip != 12 ) && ( ip != 14 ) && ( ip != 16 )){
     cout << "IP is not neutrino.. " << ip << endl;

## check nucleon index, idx

     ip = (nvect->PartInfo(idx))->fPID;
     if (( ip != 2212 ) && ( ip != 2112 ) && ( ip != 3122 ) &&
          ( ip != 2224 ) && ( ip != 2114 ) && ( ip != 1114 )){
        cout << "IP is not nucleon " << ip << " mode= " << mode << endl;
        return -1;
      }
## check outgoing nucleon index
     if ( mode == 2 ){
        idx = 4;
        e1 = (nvect->PartInfo(4))->fP.E();
        e2 = (nvect->PartInfo(5))->fP.E();
        if ( e1 < e2 ){
          idx = 5;
        }
     }

## opening angle
     TVector3 p1,p2;
      Double_t costheta;

      p1 = (nvect->PartInfo(idx1))->fP.Vect();
      p2 = (nvect->PartInfo(idx2))->fP.Vect();

      costheta = cos(p1.Angle(p2));