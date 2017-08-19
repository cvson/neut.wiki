Using ``PartInfo" to retrive information
* 0 is neutrino
* lepton: index = 3 if mec and =2 if others
* incoming nucleon 1: index = 1, except mode = 16 and 36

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