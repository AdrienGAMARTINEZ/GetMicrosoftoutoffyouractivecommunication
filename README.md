# GetMicrosoftoutoffyouractivecommunication

Type netstat -ano on Invite de commandes or cmd on the Windosw search bar
You will see a lot of connections from your pc to other components.

Here we want to get out microsoft to stop communicating with our pc.
Click on Windows + R
Then type services.msc

You will see the list of all your local Services
Search "Connected user experiences and telemetry" click on it
Then on Starting Type change to "Desactivated"
Go in the other window "Recuperation"
Change the 3 different failures to "Do nothing"

Then click on Apply and then on OK.

Then try again netstat -ano and you can see way less connections to other pcs.
For me i had 27 lines ESTABLISHED and now i have 14 lines ESTABLISHED.

I am still working on getting to know the rest to own who i am being connected with.
  
