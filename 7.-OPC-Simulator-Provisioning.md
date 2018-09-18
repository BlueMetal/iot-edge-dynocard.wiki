
# Provision an OPC simulator VM

## Provision a Windows VM in Azure
### Step 1: Provision the host
1. Provision a virtual machine running SQL Server via the instructions [here](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/sql/virtual-machines-windows-sql-server-iaas-overview). 
2. In section 3 of the Azure portal settings for the VM, change the Network Security Group (NSG) setting to "Advanced".
3. Click on the NSG and select the option to "Create new".
4. There should be a rule to allow Remote Desktop (RDP) access.  Under that rule, click the option to "Add an inbound rule" to allow the inbound port 49380, as shown here:
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/set-new-nsg-rule.png" width="700" height="500"/>
<br>
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/inbound-rule-settings.png" width="250" height="500"/>

6. Also, select the option to enable SQL Server authentication as shown here:
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/sqlauth.png" width="250" height="250"/>

### Step 2: Configure SQL Server
1. Once you have created the VM, log on to the machine. In the start menu, you should a folder named Microsoft SQL Server Tools. Expand that folder and click Microsoft SQL Server Management Studio (SSMS).

2. Once SSMS is running, right click on the "Databases" node and select the option to "Import Data-tier Application" as shown here:
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/import-datatier-app.png" width="250" height="250"/>

3. When prompted for the BACPAC file to import, select "Browse" and then select the Dynocard.bacpac file in the infrastructure directory, as shown here:
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/select-bacpac.png" width="250" height="250"/>

4. After selecting the .bacpac file, you can leave the default settings for the remainder of the options and select Next. The import wizard should complete and once it completes, there should be a new database name 'Dynocard' in the server explorer window.

### Step 3: Install the OPC software
1. After configuring SQL Server, download and install the OPC simulation software from [this link](https://www.softwaretoolbox.com/topserverv6/topserverfreetrial.html). You will have to enter your name and basic contact information and click "Submit" to receive the download link. Save the installation file locally on the VM and run the installation.

2. You may be prompted to restart your VM during some of the initial steps of the installation. During the installation, you can leave the settings with the default values. Toward the end of the installation wizard, you will be prompted to supply an administrator password. If you do not wish to supply a password, simply check the box to "Skip setting a password at this time" and continue to the next screen.

## Configure the OPC software
1. Right click on the Top Server icon in the system tray and select the OPC UA Configuration manager as shown here;
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/opc-ua-config1.png" width="250" height="250"/>

2. In the "Server Endpoints" tab, select the entry that contains your VMs DNS name, then check the box to enable it.
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/opc-ua-config2.png" width="350" height="350"/>

Then, click "Close".

3. Launch the OPC simulator software that was previously installed. There should be several items in the Project explorer window.  If you would like to simplify that window, you can click "View" in the menu bar and uncheck all options except for "Connectivity."

4. Right click on "Connectivity" and select the option to create a "New Channel".

5. For the type of channel, select ODBC Client and click "Next".

6. Name the channel appropriately and select the default options for the next two screens.

7. On the data source selection screen, select the "..." option to launch the DSN creation wizard, as shown here:
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/opc-ua-config3.png" width="350" height="350"/>

8. Click the "Configure DSN" option, and then select the "System DSN" tab , then "Add" to add a new DSN.

9. Scroll to the bottom of the list and select the "ODBC Driver 13 for SQL Server" option and click Finish.

10. Name the System DSN and enter the VM name as the server name. Click "Next".

11. Select the option to use SQL Server authentication. For the user name and password, use the username and password used to when provisioning the VM. Click "Next".

12. Select the option to "Change the default database to:" and then select the DB you created in Step 2 (from the .bacpac file). Click "Next".

13. Click "Finish" and the "Test Data Source" to make sure everything is configured correctly. You should see a message similar to this:
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/dsn-config1.png" width="350" height="350"/>

14. Click "OK" to close the open DSN configuration windows and make sure the DSN you just created is selected in the data source selection dialog, as shown below, then press "OK".
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/dsn-config2.png" width="350" height="350"/>

15. Enter the username and password for the data source. This should match the username and password you just entered for the DSN. Click "Next" then "Finish".  There should be a new channel in the server explorer window.

16. Select the "add a device" option.

17. Keep the default values for the device and click "Next" until you are able to enter a Parent Group name, shown here:
<img src="https://github.com/BlueMetal/iot-edge-dynocard/blob/master/images/add-device1.png" width="350" height="350"/>

Click "Next".

18. For Access Method Selection, select "Query". Click "Next".

19. Paste the following query into the query entry field:

    SELECT h.[CH_ID], [CH_SCALED_MAX_LOAD], [CH_NUMBER_OF_POINTS], [CH_GROSS_STROKE], [CH_NET_STROKE], [CH_PUMP_FILLAGE], [CH_FLUID_LOAD], [CH_SCALED_MIN_LOAD], [CH_STROKE_LENGTH], [CH_STROKE_PERIOD], [CH_CARD_TYPE], [CD_POSITION], [CD_LOAD] FROM [CARD_HEADER] h JOIN [CARD_DETAIL] d ON h.[CH_ID] = d.[CH_ID] ORDER BY [CH_ID], [CH_CARD_TYPE]

20. Click "Validate" to confirm everything has been set correctly.

21. Enter CH_ID as the trigger column. Click "Next".

22. Click "Next" to keep Write Access disabled.

23. Change the query interval to 5000 ms (5 sec). Click "Next".

24. Click "Finish".

25. 