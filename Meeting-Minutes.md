1. [Wednesday Jan 21](#M1)
2. [Thursday Jan 29](#M2)
2. [Monday Feb 02](#M3)
3. [Monday Feb 09](#M4)

<a name="M1"></a>
## Wednesday Jan 21
Attendance: Ben, Jordan, Marcus, Steve

* Met to discuss questions to ask prof when we meet next week.
* Discussed weekly meeting date and decided **Mondays at 5PM** would work

<a name="M2"></a>
## Thursday Jan 29
Attendance: Ben, Tamara, Jordan, Marcus, Steve, Prof, TA

* Met with the prof and TA and asked the questions below
* TA is able to meet with us Mondays at 5 however we won't be this upcoming Monday as there won't be much project progress between now and then

* **What sort of system do they want?**
 * A system to interact with Slicer open source software to manipulate xrays images and mri dicom images
* **Do they want use to write an application of some sort of interface to replace mouses?**
 * Basically. The software we right will interface with Slicer to act as a mouse/keyboard replacement for manipulating images
* **OS? If is abnormal will they provide a key for us?**
 * Windows 7
* **Do they have hardware for us?**
 * Yes, one armband, another one is likely to be ordered. At least one kinect is available.
* **Kinect 360 vs One?**
 * The old one since the new one requires Windows 8.
* **Kinect at all with how the armband works?**
 * Last years project used connect. The armband is new this year. We’re looking at kinect solely for spatial tracking while the armband will be used for gesture recognition.
* **Do we get the hardware to take with us or do we have to go to a lab**?
 * We can take the hardware home
* **What do the doctors use already?**
 * Doctors use the Slicer software or similar programs already
* **Can we see how an OR works? (Contact would have to set us up)**
 * We will be able to meet with radiologists and potential a cardiac surgeon to ask questions
* **Is there any research in the arm fatigue for these things?**
 * This is something we can research as well as potential as related questions to the doctors about
* **What already exists?**
 * We will have access code and results of last years project where they used the kinect

<a name="M3"></a>
## Monday Feb 02
Attendance: Ben, Jordan, Marcus, Steve, Tamara

<a name="M4"></a>
## Monday Feb 09
Attendance: Ben, Jordan, Marcus, Steve, Tamara

* **Concerns about armband gestures.**
 * There is concerns about waving and fist moving. 
* **Dropping the Kinect**
 * The arm band has allot of features the Kinect provided with higher accuracy
 * Future groups may do Kinect when upgrading to new version
* **4 Parts to project**
 * Getting input from arm band MYO API
 * Paraview UI for slicer default UI in python
 * Windows hot keys
 * Slicer overlay UI
* **Things to do for this week**
 * Meet with Peire about slicer software
 * Find out what is the most important functions for slicer
 * Focus on getting some of the functionality
* **Things to potentially do**
 * Slicer overlay (ex. Highlighting what is selected because mouse is hard to see)
* **Focus on core functionality**
 * There will be other groups so focus on getting on the core functions
* **Things to break up into groups**
 * Getting Key bindings API**
 * Figuring out arm band actions
 * Putting Key bindings into slicer
 * Paraview (Python UI stuff)
* **Lots of old freeware is now owned by apple...**
* **Halfway prototype**
 * Mouse
 * Keyboard
* **Tasks for break**
 * Marcus: Capture signals from Myo
 * Steve: Key Board
 * Tamara: Cuba (Jerk), bring rum and cigars
 * Jordan: Mouse Movement 
 * Ben: If (secondArmband.aquired()) {work_with_armband();} else { become_ethical();}, look at other potential controls we need
* **Mouse input to gen**
 * Scroll up
 * Scroll down
 * Left click
 * No care about left click
 * Movement
* **Keyboard**
 * Arrow keys
 * v
* **Myo**
 * Scrolling is most important
 * Other things less important