The API/A filing is the first step to file for new satellite frequencies. The procedure shown here focuses on the frequency filing for satellites operating in the [Amateur Radio service](https://en.wikipedia.org/wiki/Amateur_radio_frequency_allocations#Space_operations) and it incorporates the changes from [WRC-19](https://www.iafastro.org/assets/files/static/committees/am-wrc-19-outcome-iaf-20.pdf).

# Required software

* [Space Caps v9](https://www.itu.int/en/ITU-R/software/Pages/spacecap.aspx): required to create the necessary .mdb file so submit to ITU. **NOTE:** the aplication runs only under Windows.

# Preparing the MDB file
1. Start Space Caps, the application looks like the following screenshot.

[[Images/preparing_api/initialpage.png|Space Caps initial screen]]

2. Select the **API** tab and click on **New Notice**

[[Images/preparing_api/newapi.png|New API]]

3. The following screen will show up:

[[Images/preparing_api/api1stscreen.png|API 1st screen]]

The important fields to consider are:
  * **Date**: this is the date of creation (the current day is usually fine)
  * **A1f1.Notifying administration**: this is the code of the national administration (your country) used to file this application to ITU
  * **Administration Serial Nbr**: this is an _optional _field identifying your application. Leave blank if unknown.
  * **Geostationary / Non Geostationary Satellite network**: this specifies the type of satellite network in the filing. Typically this is a Non Geostationary network.
  * **Notice intended for**: this specifies what is the purpose for this API. Usually this is a new appliction (_Add_) but you can also modify (_Mod_) or suppress (_Sup_) an existing API. In the latter two cases, you have to insert the API number in the fiels **BR Identification No. of the Satellite Network to be Modified**.

4. If you selected to add a new satellite network, a window like the following one will show:

[[Images/preparing_api/newnetwork.png|New Network]]

The important fields to consider are:
  * **A1a. Identity of the network**: here you should type the name of the new satellite. Type a new value and do not click on the dropdown button as the network is new and not already in the database). In case you are modifying an existing network, you can select the name from the dropdown menu.
  * **A1g. Short Duration Mission**: this does not apply to amateur satellites but for further details please check [here](https://www.iafastro.org/assets/files/static/committees/am-wrc-19-outcome-iaf-20.pdf).
  * **A4b1. Number of Orbital planes**: nomber of orbital planes for the constellation being filed. In case the filing is for a single satellite, select 1.
  * **A4b2. Reference body**: body around which the satellite is orbiting. Normally this would be _Earth_.
  * **A4b1a. Constellation**: tick the checkbox in case you are filing for a constellation. Do not do it for a single satellite.
  * **A4b3a. Nbr of Satellites to NH**: maximum number of satellites simultaneously transmitting in the Northern emisphere. Set to 1 in case you are filing for a single satellite. 
  * **A4b3b. Nbr of Satellites to SH**: maximum number of satellites simultaneously transmitting in the Southern emisphere. Set to 1 in case you are filing for a single satellite. 

5. After you selected Earth as the orbiting body, the following one will show:

[[Images/preparing_api/newnetwork1.png|New Network orbit]]

The important fields to consider are:
  * **A1a. Identity of the network**: here you should type the name of the new satellite. Type a new value and do not click on the dropdown button as the network is new and not already in the database). In case you are modifying an existing network, you can select the name from the dropdown menu.
  * **A1g. Short Duration Mission**: this does not apply to amateur satellites but for further details please check [here](https://www.iafastro.org/assets/files/static/committees/am-wrc-19-outcome-iaf-20.pdf).