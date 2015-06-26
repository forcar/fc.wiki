#### **fcMon.kumac**  

***

#####Purpose: Plot histos of Forward Carriage raw data created in et2rzh.c program. 
#####Usage: fcMon#plothw \<args\> for slot,channel plots
#####Usage: fcMon#plotfc \<args\> for forward carriage detector coordinates
#####Args: \<run\> \<sec\> \<det\> \<opt\> \<zca\> \<linlog\> \<path\>
    <run>=Run number
    <sec>=Sector
    <det>=0,1,2, for ecal,pcal,ftof
    <opt>=ped,raw,adc,tdc (ped=pedestals,raw=PMT pulse shape distribution in raw mode)
    <zca>=Maximum z-scale in plot
    <linlog>=lin or log for z-scale
    <path>=. for local file


####Required files:
* pawlogon.kumac, utilGenColormap.kumac, higz_windows.dat, forcar-s[sec]-[run].rzh

####Example Plots:
    PAW>fcMon#plothw 142 1 ftof ped path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-ftof-ped.png)

    PAW>fcMon#plothw 142 1 pcal raw 1e5 path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-pcal-raw.png)

    PAW>fcMon#plothw 142 1 ecal raw 1e5 path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-ecal-raw.png)

    PAW>fcMon#plothw 142 1 ftof raw 1e5 path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-ftof-raw.png)

    PAW>fcMon#plothw 142 1 pcal adc 1e2 path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-pcal-adc-hw.png)

    PAW>fcMon#plotfc 142 1 pcal adc path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-pcal-adc-fc.png)

    PAW>fcMon#plotfc 142 1 ecal adc path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-ecal-adc-fc.png)

    PAW>fcMon#plotfc 142 1 ecal tdc path=.
![](https://github.com/forcar/fc/blob/master/kumacs/screenshots/fcMon-ecal-tdc-fc.png)

