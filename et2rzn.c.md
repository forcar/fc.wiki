#### **et2rzn**  

***

#####Purpose: Reads Forward Carriage raw data and creates PAW ntuples. 
#####Usage: `et2rzn <input> <runno> <sector> <maxev>` 
#####Optional arguments: `<det> <slot> <thrsh> <nskp> <ymax>` 
    <input>="et" or evio filename
    <runno>=Current run number shown in RunControl
    <sector>=Sector on which DAQ is running
    <maxev>=Maximum events to accumulate
 
#####Output:
* Creates ntuple file 'forcar_s\<sector\>_\<runno\>.rzn' for use with fcMuon.kumac. 

#####Restrictions: 
* Single sector readout only.   
* DAQ must be running in ET mode. 