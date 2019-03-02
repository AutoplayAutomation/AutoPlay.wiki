AutoPlay plugin provides a mechanism for interaction between AutoPlay client and Unity application. You just need place the AutoPlay plugin folder inside assets folder in your unity project and attach it to Unity application.

### Steps

* Download AutoPlay Plugin for Unity [Unity Plugin](https://github.com/AutoplayAutomation/Unity_AutoPlay_Plugin). There are two versions of plugin - one for NGUI and one for UGUI 

* Place Plugin to Assets Folder 

* Attach plugin to any long-lived GameObject or Controller 

 `new GameObject("Automation").AddComponent<AutoPlay.Unity.StartPlay>().transform.parent = transform.parent; `

Or create  MonoBehaviour script  with code provided below : 

`void Start () { if(GameObject.Find("AutoPlayAutomation") == null){ DontDestroyOnLoad(new GameObject("AutoPlayAutomation").AddComponent<AutoPlay.Unity.StartPlay>()); } } `

and attach this script to any long-lived game object (main camera, music controller). 

 * Package and run Unity application 

#Note: For iOS you need to add IOKit.framework to Linked Frameworks and Libraries in xCode project General Settings. 
IOKit.framework stored at Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk/System/Library/Frameworks/
 
After start application on mobile device, AutoPlay logo should be presented in the top left corner. 

![logo](https://github.com/AutoplayAutomation/Unity_AutoPlay_Plugin/blob/master/Documentation/img/logo.png)
