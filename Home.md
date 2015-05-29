#### **FCMON** (**_F_**orward **_C_**arriage **_Mon_**itor)

***

#####Purpose: Display scalers for DSC2 and FADC250 modules on forward carriage.

#####Usage: `fcmon` on any CLON machine. 

#####Restrictions: FADC scaler readout currently implemented only on Sector 1. 

#####GUI IMAGE:
* Buttons to select Sector (1-6) , Detector (ECAL,PCAL,FTOF) and Crate (FADC,DSC2)
* Menu item _Monitor/Scalers_ to display scaler tabs, shown below.

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_GUI_2015_05_29__09_15_23.png)

#####SLOTS TAB:
* Shows scalers using slot/channel format
* Slot numbers read directly from hardware

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_TAB1.png)
 
#####RATES TAB:
* Shows scalers rates in Hz using detector/view/PMT format 
* Buttons for accumulating counts and Y-axis LIN/LOG

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_TAB2.png)

#####STRIPCHARTS TAB:
* Shows scaler rates (Z-axis) as stripcharts using detector/view/PMT format
* Buttons for Z-axis LIN/LOG and slidebar for adjusting ZMIN/ZMAX.

![](https://github.com/forcar/fc/blob/master/fcmon/screenshots/FCMON_TAB3.png)