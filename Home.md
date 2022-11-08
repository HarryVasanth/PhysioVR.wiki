![image](https://user-images.githubusercontent.com/14015057/200624336-81c0251b-f3aa-4da2-8e3c-839f98f7a3d9.png)
  

**WELCOME!**  
  
This is the home of **PhysioVR** wiki.  
  
The **PhysioVR Open-Source** project aims to facilitate the development of multiple mobile virtual reality experiences which enables the integration of physiological data for further environment adaptation. Additionally, it allows the possibility of connecting to an external mobile application (**PhysioWOz - Open-Source**) which enables changing environment parameters for a controlled virtual experience.  
**PhysioVR** it's built in [Unity 3D Game Engine](http://unity3d.com/) (V5.3) and uses C# as main language.  

1. <a href="#modular">SYSTEM MODULAR ARCHITECTURE OVERVIEW</a>
1. <a href="#PhysioADAPT">PhysioADAPT</a>
1. <a href="#PhysioWOz">PhysioWOz</a>
1. <a href="#PhysioSENSE">PhysioSENSE</a>  
 
<a name="modular" />
# SYSTEM MODULAR ARCHITECTURE OVERVIEW
  
The following diagram represents an overview of the data flow and the modular architecture of the system. There is a more detailed explanation of each module on each related section.  
  
   
 
![image](https://user-images.githubusercontent.com/14015057/200624406-dd99cd1c-8b03-4507-894e-6db4b35c6491.png) 
  

  
<a name="PhysioADAPT" /> 
# PhysioADAPT  
  
[**PhysioADAPT**](https://github.com/HarryVasanth/PhysioVR/wiki/PhysioADAPT) is responsible to receive streaming data from PhysioSENSE and PhysioWOZ and process it to enable environment adaptation to better suit user needs.

<a name="PhysioWOz" />
# PhysioWOz

[**PhysioWOz**](https://github.com/HarryVasanth/PhysioVR/wiki/PhysioWOz) is built in parallel with **PhysioADAPT**. This project is also built in Unity 3D Game Engine.  
The **PhysioWOz** contains three main modules, the **Connector**, the **Data Exporter** and the **Manager**. Their responsibilities are very similar as the ones found in **PhysioADAPT**.  
Updatable variables are instantiated as interface elements which enables manual editing of environment variables. 

<a name="PhysioSENSE" />
# PhysioSENSE

Link to [**PhysioSENSE**](https://github.com/HarryVasanth/PhysioVR/wiki/PhysioSense) page.
