References:

https://stealingthe.network/quick-guide-to-installing-bloodhound-in-kali-rolling/


Getting Started

1. Ensure an up-to-date system.

	# apt-get update

 
2. Installing Bloodhound

	# apt-get install bloodhound


3. Change the Default Password for Neo4j

	# neo4j console

	*We now have a remote interface available at http://localhost:7474. Let’s head over there via a browser and change that default password. You will also see that it enabled Bolt on the localhost, we need this for later.

	*Login with the default credentials (below) you will then be asked to change the password :-

    		Username: neo4j
    		Password: neo4j

	*Go ahead and complete the password change and close the browser window.

 
4. Let the Hound See The Blood

	Pop a new terminal window open and run the following command to launch Bloodhound, leave the Neo4j console running for obvious reasons.

	# bloodhound

	*As you can see, Bloodhound is now running and waiting for some user input. Earlier when launching Neo4j it also enabled Bolt on bolt://127.0.0.1:7687. You need to use this as your Database URL.

    		Database URL – bolt://127.0.0.1:7687
    		Username – neo4j
    		Password – your newly changed password

	*Hit login and you should be presented with the Bloodhound tool minus any data. You can now import your data and get analyzing.  
	*Use CTRL-R if unable to see the GUI



https://thenoobsway.com/active-directory-reconnaissance-using-bloodhound/

Running Sharphound


Sharphound is a script used for collecting data of computers, users, groups and sessions in an active directory scenario, it comes in two modes

	# git clone https://github.com/BloodHoundAD/BloodHound
	
	# cd BloodHound


    		Step-1: Importing the Sharphound module into powershell

			Import-Module \path\to\sharphound.ps1

    		Step-2: Collecting Bloodhound Data

			Invoke-Bloodhound
	
	Download the file onto the attacker machine, either through Empire or some other means

	# download <filename.zip>

	Drag the zip file into the BloodHound GUI

	Click on the queries and gather all the information you need





