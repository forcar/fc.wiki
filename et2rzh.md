#### **et2rzh**  

***

#####Purpose: Read Forward Carriage raw data from ET Ring and create monitoring histograms. 

    Usage: et2rzh <input> <runno> <sector> <maxev> <det> <slot> <thrsh> <nskp> <ymax> 
    Purpose: Creates histo file 'forcar_s<sector>_<runno>.rzh' for use with fcMon.kumac 
    Purpose: Also use as realtime monitor of FADC data in raw mode 
    <input>=Enter et or evio filename
    <runno>=Current run number shown in RunControl
    <sector>=Sector on which DAQ is running
    <maxev>=Maximum events to accumulate
    Optional arguments:
    <det>=0,1,2 for ecal,pcal,ftof 
    <slot>=FADC slot <3-10,13-16 (FTOF,PCAL) 13-18 (ECAL)>
    <thrsh>=For at least one channel per slot pulse sum must exceed <thrsh> 
    <nskp>=Skip <nskp> events before plotting 
    <ymax>=Max y scale of FADC vs. samples  

#####Restrictions: 
* Single sector readout only.   
* DAQ must be running and et2rzh run from one of the six ROCs for that sector.
