<h1>Welcome to the IDC_F wiki!<h1>
<p>
Clone the project using git : git clone https://github.com/raphaexl/IDC_F.git <br>
<img src="https://github.com/raphaexl/IDC_F/blob/main/Picts/git_clone.png"/><br>
it will be cloned in a folder called IDC_F or clone it to a new repository if you want by specifiying the new folder name<br>

The project was made using Unity 2019.4.15f1LTS Personal Edition with android modules installed <br>
Better use the exact version (2019.4 ... LTS) or unless you know what you are doing !<br>
Using Unity Hub add the project IDC_F to the list and open it<br>
<img src="https://github.com/raphaexl/IDC_F/blob/main/Picts/hub_open.png"><br>
Then go to Edit->Preference->External Tools, go to <a>https://developers.google.com/ar/develop/unity/android-11-build</a><br>
and follow the instructions regarding: Unity 2019.3 and 2019.4 !
<br>
You should be able to build the project! <br>
You do so by going to File->Build Settings <br>
Switch the platform to Android<br>
You have the choice : <br>
- build the application and copy it to your phone using drive <br>
or find a way to get the file.apk on you phone device to run it<br>
- activate the developer mode on you phone and connect to your computer refreshing, <br>
the phone should appear to be selected. Build and Run to run the application directly on your phone<br>
If you have problems just look on youtube how to build for unity for android !<br>
<img src="https://github.com/raphaexl/IDC_F/blob/main/Picts/build_setting.png"/>
<br>
</p>
<p>
If you succeeded to build the project on you phone <br>
You are now able to look inside the project to modify some things !<br>
In the Assets folder let's go !<br>
First the audio folder contains, background music file, the 360_IDC contains <br>
the corridor and other rooms mp3, the ui contains button audio clips <br>
<br>
The materials folder contains materials, material_0 is for the corridor and the others for the rooms<br>
if you happen to change a photo don't forget to update the texture component in the inspector<br>
<br>
The textures folder contains idc_tex(couloir.jpg, salle_1.jpg ....) they are the photos you change for changing the 360 photos<br>
<br>
For any other thing no need for explanation since you know what you're doing!
<br>
Don't forget to open 360_Pict Scene and update doorToRoom quad position in corridor<br>
or ExitRoom_1, 2 ... quad position inside rooms (Room_1, Room_2 ...) in the scene Gameobject hierarchy.<br>
<img src="https://github.com/raphaexl/IDC_F/blob/main/Picts/last_mod.png"/>
<br>
</p>

