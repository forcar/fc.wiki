#### **FCMON** (**_F_**orward **_C_**arriage **_Mon_**itor)

***

#####Purpose: Display scalers for DSC2 and FADC250 modules on forward carriage.

#####Usage: `fcmon` on any CLON machine. 

#####Restrictions: FADC scaler readout currently implemented only on Sector 1. 

#####GUI IMAGE:
* Buttons to select Sector (1-6) , Detector (ECAL,PCAL,FTOF) and Crate (FADC,DSC2)
* Menu item _Monitor/Scalers_ to select display tabs, shown below.

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_GUI_2015_05_29__09_15_23.png)

#####SLOTS TAB:
* Shows scalers in slot/channel format
* Slot numbers read directly from hardware

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_TAB1_2015_05_29__09_34_22.png)

#####RATES TAB:
* Shows scalers in detector/view/PMT format 
* Buttons for accumulating counts and Y-axis LIN/LOG

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_TAB2_2015_05_29__09_34_49.png)

#####STRIPCHARTS TAB:
* Shows scaler stripcharts in detector/view/PMT format
* Buttons for Z-axis LIN/LOG and slidebar for adjusting ZMIN/ZMAX.

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_TAB3_2015_05_29__09_35_30.png)