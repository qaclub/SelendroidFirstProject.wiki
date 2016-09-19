## **How to use Selendroid framework**

**_Preparations_**

The manual mainly write for Windows users. For Linux and Mac it's pretty similar.
Please download Android studio here - https://developer.android.com/studio/index.html
Start to install studio. Copy path to android sdk during installation. It will be something like that C:\Users\yourusername\AppData\Local\Android\sdk

After the installation please set up two environment variables.
Click start menu -> right click on 'Computer' -> Properties -> Advanced system settings -> Environment variables -> Add new system variables. 
You need to add two variables named JAVA_HOME and ANDROID_HOME. 
Value should be path to jdk for JAVA_HOME and path to android sdk for ANDROID_HOME
Reboot.

Open folder with android sdk.
You'll find here to .exe files. AVD.exe and SDK.exe. 
Launch SDK.exe.
In opened window click on Android 7.0 (or another chosen version) and click 'Install 23 packages' (quantity can vary), accept license and wait till the end of downloading.
Then close this window and launch AVD.exe.
This window will create virtual device with chosen android version.
Click 'Create' then fill all fields (experiment here, you can create several devices with different settings) and click 'Ok'.
If you did everything properly new Android Virtual Device (AVD) will be added. Choose it and click 'Start' button. Wait till android loaded fully. 

Clone this project and import to your favorite IDE. Run test.

**_How to find 'appId'_**

Add breakpoint to that line 
`driver = new SelendroidDriver(capabilitites);`
and run script in debug mode.
When thread will pause open this link [http://localhost:4444/wd/hub/status](http://localhost:4444/wd/hub/status)

Find 'appId' and copy value. Don't mess up with this appId - "appId":"io.selendroid.androiddriver:0.17.0" this is part of selendroid and we don't need this. For our .apk file 'Russian_English_Translator_v2.1.7.apk' it will be "appId":"com.vertaler.ruen:2.1.7"
Stop thread.
Remove break point. Add com.vertaler.ruen:2.1.7 string to the SelendroidCapabilities.

**_How to find elements locators_**

Add breakpoint to that line 
`driver.findElement(By.id("etInput")).sendKeys("test text");`
When you will write new test you can add any line that you want just to start debugging. For example `System.out.println("Hello world!");` and add breakpoint.
Debug your project one more time.
When thread will pause open that link - [http://localhost:4444/inspector](http://localhost:4444/inspector)

You will see list of elements that present on current page of your application. If you change the page you need to refresh the page. 

That's all! Happy coding!
