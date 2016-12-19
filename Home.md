## Welcome to the ONAPP wiki!


## Mobile Application

Xcode 8.1 (8B62) Software Development Studio
Swift 3 Language
OS Version: iOS 10.1.1
Build: 14B100
Release: October 31, 2016
CocoaPods Dependency Management
JTAppleCalendar Library for Calendar Integration

## Database and Web Services

Firebase by Google
jSON, NoSQL Database

## Other Tools Used

GitHub – Repository Management  (https://github.com/cakyel/ONAPP)
Roadmunk – Project Planning (https://app.roadmunk.com/publish/8f1b4b594dbbd3dd3fb6861c71893b908538baea)
Sketch – UI Design and Mock-ups 
 
GitHub Wiki – Documentation (https://github.com/cakyel/ONAPP/wiki)

.

## Initialization of the Project

1.	Download and install Xcode from Apple App Store.


 
2.	Open Xcode and click ‘Create a new Xcode project’ button.

 

3.	Select ‘Single View Application’ and click ‘Next’ button.

 
4.	Fill ONAPP as project name and click ‘Next’ button.

 

5.	Choose a suitable directory and click ‘Create’ button.

 

6.	Note the Bundle Identifier ‘HCA.ONAPP’ on General Screen. It will be used on Firebase.

 

7.	Open firebase.google.com on a browser and sign up.

8.	After sign up, log in the web site and click ‘GET STARTED FOR FREE’ button.

 

9.	Click ‘CREATE NEW PROJECT’ button.

 

10.	Fill a Project Name and choose your Country. Then, click ‘Create Project’ button.

 

11.	Click ‘Add Firebase to your iOS App’ button.

 

12.	Fill Bundle ID to iOS Package Identifier and click ‘Add Application’ button.

 

13.	Copy the downloaded GoogleService-Info.plist file to your project folder, add it into your project and click ‘Continue’ button.

 

14.	Look for the instructions and head for the next step.

 

15.	Open Terminal, enter ‘cd Desktop/Project/ONAPP’.

 

16.	Enter ‘pod init’. Your podfile is created.

 

17.	Enter ‘vim podfile’ and hit enter, podfile will be opened.

 

18.	Enter pod ‘Firebase/Core’ under ‘Pods for ONAPP’.

 

19.	Click ESC several times. Then, click ‘command :’, then ‘x’ and press Enter to quit.

 

20.	Enter ‘pod install’. Pods will be installed.

 

21.	Copy the Firebase configuration code into the AppDelegate file in the project. Build the project and you are ready to go!