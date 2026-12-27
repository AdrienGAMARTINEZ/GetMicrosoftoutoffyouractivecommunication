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
For me i had 13 less liens established after that while i had my browser and wifi up so it could be a wrong number.

After trying netstat -ano without wifi connected and any browser to check the background connections, i had only 3 lines with a status as established which was my own pc for 2 lines and a Microsoft stuff HxOutlook 1 line.

  
Second thing:
Click on Windows + I
Go in Confidentiality and Security then recommendations and offers desactivate the 5 things which were activated between "Autorize ..." and "Publicity identifier".

Go back to Confidentiality and Security and go in Diagnostics and comments and deactivate "Send data  of facultatives diagnostics" then click on the button delete next to Delete diagnostics data.
On the same page, you can set up the comment frequency to Never as well.
