## [Home](Home) > [Test Plan](Test-Plan)

___

Some features of the Engine might not be functioning for a variety of reasons.

___

##Setup  
1. Simply have the game downloaded.  

___  

###  Launch the game

***Pre-Use***  
1. Have the game download and built, and attempt to launch it.  

***Post-Use***  
1. The game should launch into its menu.  
___   
 
## Module Testing:
_You will need a working internet connection for these tests_  

###  Select Sample Module
_[A link to the Sample Module](https://github.com/Terasology/Sample)_ 
  
***Pre-Use***  
1. Click on the 'Singleplayer' button in the menu.
2. Click on the 'Create' button. 
3. Then, click on the 'modules'
4. Find, select, and download the Sample Module
5. Click on the 'Activate' button.

***Post-Use***  
1. The words 'Sample Module' in the list should be green. 


###  Deactivate the 'Sample Module'

***Pre-Use***  
1. You must have the 'Sample Module' activated in the list.  
2. You must click on the 'Deactivate' button.  

***Post-Use***  
1. The words 'Sample Module' should no longer be green.  
2. The text should still be white, and have the ability to be activated (I.e. it should still be downloaded).  


###  Activate 'Cooking Module'
_[A link to the Cooking Module](https://github.com/Terasology/Cooking)_  

***Pre-Use***  
1. Click 'Singleplayer' from the menu.  
2. Click the create button.  
3. Click the 'Modules...' button.  
4. Find the 'Cooking' module  
5. Download the module and all the dependencies  

***Post-Use***  
1. You should be able to 'Activate' the cooking module  
2. Upon activating the cooking module, the text should become green.  


###  Dependencies

***Pre-Use***  
1. Click on the 'Singleplayer' button from the menu  
2. Click on the 'Create' button  
3. Click on the 'Modules...' button  
4. Only 'Activate' the 'Cooking' module  
5. Scroll up and down the list.  

***Post-Use***  
1. Upon scrolling up and down the list of Modules, the dependencies, such as 'Durability' and 'Fluid', for the 'Cooking' module should be yellow  


###  Deselect all 'Modules' button

***Pre-Use***  
1. Repeat steps mentioned above to activate 'Cooking' module and dependencies  
2. Click on the 'Disable All' button  

***Post-Use***  
1. All the previously activated Modules should now be deselected  
2. The only Module that is yellow should be 'Core Content'  

***


###  Preview World

***Pre-Use***  
1. Activate the 'Core Content' module, when starting a new game  
2. Choose a world generator  
3. Click on 'Details...' next to the seed  
4. Set the tree-density to .20 if it isn't already there, then hit preview  
5. Increase the tree-density dramatically, then hit preview to see the change in tree density in the preview  

***Post-Use***  
1. The difference in the two different previews should be very noticable within the preview.  
***  

###  Change player name

***Pre-Use***  
1. From the menu, click on the 'Settings' button  
2. Then, click on the 'Player' button  
3. Change your player name from whatever it was previously to something else.  

***Post-Use***  
1. Create a new world  
2. Upon entering the world, open up the console and type say followed by some text, and then hit enter.  
3. If the game returns the name you've set plus the text you typed, it's worked properly.  
***  

###  Join a multiplayer game
_You will need a working internet connection for this test_  

***Pre-Use***  
1. Click on 'Join Game'  
2. Click on the server, Official Event Host, at the address testserver.terasology.net, in the list, since there might be errors unprecedented if users do use different server.   
3. Try to join the server  

***Post-Use***  
1. It downloads any necessary dependencies for the server, you don't have.  
2. It properly loads you into the world.  
***  

###  Leaving a multiplayer server (without closing the game)

***Pre-Use***  
1. Hit the button to pull up the menu, default is Escape  
2. Click on 'Exit to Main menu'  

***Post-Use***  
1. It should bring you to the main menu.  
***  

###  Change language from 'English' to 'Spanish'

***Pre-Use***  
1. Click on 'Settings'  
2. Click on 'Player'  
3. Change language from 'English' to 'Spanish'  
4. Click 'Ok'  

***Post-Use***  
1. See if the menu is now entirely in Spanish.  
***  

###  See if Credits work

***Pre-Use***  
1. Click on the 'Credits' from the menu  

***Post-Use***  
1. See if the credits scroll through  
***  

###  Delete World

***Pre-Use***  
1. Already have an existing world.  
2. Click on the name of the existing world, and then click delete.  

***Post-Use***  
1. The world should no longer be in the list.  
2. The world should also be deleted from your hard drive.  
3. When you open up singleplayer, the save game path should be shown at the bottom of the page. 
4. Follow the save game path, and see if a folder by the name of the previously existing world you had deleted.
5. If it isn't there. It was deleted correctly.   
***  

###  Change mouse sensitivity 

***Pre-Use***  
1. Open up the 'Settings'  
2. Click on 'Input'  
3. Decrease the mouse sensitivity bar.  

***Post-Use***  
1. See if the mouse sensitivity is noticeably different.  
***  

###  Key bind

***Pre-Use***  
1. Open up 'Settings'  
2. Click on 'Input'  
3. Change key-bind  

***Post-Use***  
1. Return to game, and press the key that you bound to see if the effect is in action.  
***  

###  Set audio settings

***Pre-Use***  
1. Open up 'Settings'  
2. Click on 'Audio'  
3. Change audio settings  

***Post-Use***  
1. See if the audio changes have been put into use.   
***  

###  Set video settings

***Pre-Use***  
1. Open up 'Settings'  
2. Click on 'Video'  
3. Change one or multiple video settings  

***Post-Use***  
1. See if the video changes have been put into effect.  
***  

###  Exit Terasology

***Pre-Use***  
1. Just click on 'Exit Terasology'

***Post-Use***  
1. The game should close. 
***  

###  Restart the game 

***Pre-Use***  
1. Restart the game  
2. Open up 'Settings'  

***Post-Use***  
1. The changes you made in the Settings (audio, visual, or input) prior to the exit, should've remained.  
***  