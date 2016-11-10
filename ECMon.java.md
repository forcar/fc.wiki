# ECMon.java
#### **[ECMon](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECMon.java)** (**_E_**lectromagnetic **_C_**alorimeter **_Mon_**itor)

***
#####Contributors: Cole Smith (UVA), Nick Compton (Ohio U), Taya Chetry (Ohio U).

#####Purpose: Display and monitor raw and calibrated data from the Electromagnetic Calorimeters.

#####Usage: [ECMon.sh](https://github.com/forcar/fc/tree/master/clas-fc)

#####Status: Both PCAL and EC Electromagnetic Calorimeters currently implemented. 

#####Description of Classes (COATJAVA 3.0 version):

ECMon extends abstract class [DetectorMonitor](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/DetectorMonitor.java) which provides the abstract methods init(),analyze() and close() and implements the COATJAVA 3.0 interfaces [IDataEventListener] (https://github.com/JeffersonLab/clas12rec/blob/ee10006aadd4bb5c59566ff846aa9e855af8c221/clas-io/src/main/java/org/jlab/io/task/IDataEventListener.java) (which provides the EVIO event to ECMon) and [DetectorListener](https://github.com/JeffersonLab/clas12rec/blob/ee10006aadd4bb5c59566ff846aa9e855af8c221/clas-detector/src/main/java/org/jlab/detector/view/DetectorListener.java) (which passes to ECMon the detector shape entered by the mouse for updating the shape color map.)

The graphical context of ECMon is provided by the [MonitorApp](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/MonitorApp.java) class, which also handles EVIO I/O from either a disk file or the ET ring.  MonitorApp displays a detector panel at top left, a set of control panels at bottom left and a monitor panel at right.  

![](https://github.com/forcar/fc/blob/master/images/ECMon-1.png)

### Detector Panel
The detector elements are built from [DetectorShape2D](https://github.com/forcar/fc/blob/1fa6fa79aabff61cea90f42f832869867add1f18/clas-fc/src/org/clas/fcmon/detector/view/DetectorShape2D.java) objects and displayed inside  [DetectorPane2D](https://github.com/forcar/fc/blob/1fa6fa79aabff61cea90f42f832869867add1f18/clas-fc/src/org/clas/fcmon/detector/view/DetectorPane2D.java) panels which are organized as layers in ECMon using  [DetectorView2D](https://github.com/forcar/fc/blob/1fa6fa79aabff61cea90f42f832869867add1f18/clas-fc/src/org/clas/fcmon/detector/view/DetectorView2D.java).  Detector layers representing **PCAL**, **ECinner** and **ECouter**
are accessible via buttons **PC**, **ECi** and **ECo** at the bottom of the detector panel.  Readout layers within each detector are displayed using buttons at the strip level (**U,V,W**) or pixel level (**PIX**).  Finally at the top of the detector panel are buttons for selecting the color map, where readout layer elements are weighted with events (**EVT**), events normalized to readout area (**NEVT**) or raw energy (**ADC U, ADC V, ADC W, ADC U+V+W**). 

![](https://github.com/forcar/fc/blob/master/images/ECMon-1-detail-1.png)

### Control Panel
The control panel implements three classes ([EventControl](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/EventControl.java), [DisplayControl](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/DisplayControl.java) and [Mode7Emulation](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/Mode7Emulation.java)).  **EventControl** displays buttons for streaming EVIO data (**>>**), pausing the stream (**||**) and single-stepping forward (**>**) or backward (**<**) through the data stream.  Duration of delay between event display updates in single event mode is available at right.  **DisplayControl** uses a slider (**FPS**) to control the refresh rate (frames/second) of the GUI.  The **ZMIN,ZMAX** sliders control the min,max setting of the colormap to enhance contrast and also affect some histogram plots.  The **OPACITY** slide blends different detector layers together.  **Mode7Emulation** panel sets parameters used in peak detection and integration of raw ADC samples when streaming MODE 1 FADC data.  Parameters may be set either manually (**User** button) or from **CCDB**.  If the **RefPeds** box is checked CCDB loaded pedestals are used, otherwise pedestals are subtracted event-by-event.  
 
![](https://github.com/forcar/fc/blob/master/images/ECMon-1-detail-2.png)

###Monitor Panel
 The monitor panel uses a JTabbedPane with each tab containing a single or multiple instances of  [EmbeddedCanvas](https://github.com/gavalian/groot/blob/5fde9af002bd5a2ead3de653b1f053a165b1ba7f/src/main/java/org/jlab/groot/graphics/EmbeddedCanvas.java) to display a group of user-defined monitored objects (Histos,graphs,tables).  Typically these monitored objects are updated according to the detector element identified by the mouse in the detector view.  Basically the framework provides the callback from the detector object mouseover to the EmbeddedCanvas and it is up to the user to decide how to map that connection to the desired monitored or calibrated object.

Each tabbed pane represents a separate class **_EC*app.java_** used to manage the organization, function and display of the monitoring task. Currently implemented are the tabs shown below.  These will be described in detail further down in the Wiki. 

![](https://github.com/forcar/fc/blob/master/images/ECMon-1-detail-3.png)

At the bottom of the monitor panel are buttons to **Clear**, **Save** or **Load** datasets (mainly Histograms).  A run number entry box (**Run:**) is provided at right.  Other buttons may appear depending on the monitoring app chosen.
  
![](https://github.com/forcar/fc/blob/master/images/ECMon-1-detail-4.png)

Detector shapes for strips and pixels are derived from CCDB using the [CalDrawDB](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/CalDrawDB.java) class written by Nick Compton.  Vertex coordinates for pixels are found from all possible U,V,W strip overlaps using Polygon2D* methods from the [javaGeom](https://github.com/dlegland/javaGeom) package.  Utility classes [Pixel.java](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/Pixel.java) and [Strip.java](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/Strip.java) are used to store relevant information needed for strip PCAL and EC PMT gain and attenuation calibrations.  Both detector shape initialization and utility class filling is performed by [ECPixels.java](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/ECPixels.java).

Mouseover callback capability was introduced by adding detectorListeners to the callbackMouseCoordinates method using a private copy of Gagik's [DetectorShapeView2D](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/DetectorShapeView2D.java) class.  Button groups to control detector element color maps as well as a Timer to control refresh rate in the absence of mouse motion were also added.

Customized control panel classes are:  [EventControl](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/EventControl.java), [DisplayControl](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/DisplayControl.java) and [Mode7Emulation](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/Mode7Emulation.java).

Customized FADC Mode1 fitter is [FADCFitter](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/FADCFitter.java).

Calibrated EC or PCAL strips are stored using the [CalibrationData](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/CalibrationData.java) class. 

#####Canvas Tab Application Classes
* [Mode1](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECMode1App.java)
* [SingleEvent](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECSingleEventApp.java)
* [Occupancy](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECOccupancyApp.java)
* [Attenuation](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECAttenApp.java)
* [Pedestal](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECPedestalApp.java)
* [Timing](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECTimingApp.java)
* [RawHistos](https://github.com/forcar/fc/blob/master/clas-fc/src/org/clas/fcmon/ui/ECRawHistoApp.java)

#####Required txt files:
* `/etc/bankdefs/clas12/*.xml` (standard component of COATJAVA distribution)
* `/etc/bankdefs/translation/*.table` (for decoding data from Forward Carriage)

#####JAR files
These JAR files should supersede any pre-existing copies in the lib/clas/* or lib/plugins/* path of COATJAVA directory: 
* [clas-fc.jar] (https://github.com/forcar/fc/tree/master/clas-fc)
* [coat-libs-2.0-SNAPSHOT.jar] (https://github.com/forcar/fc/tree/master/clas-fc)
* [clasrec-ec-2.0-SNAPSHOT.jar](https://github.com/forcar/fc/tree/master/clas-fc)

#####Sample input EVIO files:
* `/work/clas/clas12/lcsmith/clas12/forcar/gemc/fc-muon-500k-s2.evio`  
* `/work/clas/clas12/lcsmith/clas12/forcar/data/sector2_000251_mode7.evio.0`  

####GUI Mainframe
##### STRIP VIEW
![](https://github.com/forcar/fc/blob/master/images/ECMon-1.png)
##### PIXEL VIEW
![](https://github.com/forcar/fc/blob/master/images/ECMon-2.png)
##### ANIMATED VIEW
![](https://github.com/forcar/fc/blob/master/images/ECMon-3.gif)