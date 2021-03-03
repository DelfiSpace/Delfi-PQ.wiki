The API/A filing is the first step to file for new satellite frequencies. The procedure shown here focuses on the frequency filing for satellites operating in the [Amateur Radio service](https://en.wikipedia.org/wiki/Amateur_radio_frequency_allocations#Space_operations) and it incorporates the changes from [WRC-19](https://www.iafastro.org/assets/files/static/committees/am-wrc-19-outcome-iaf-20.pdf).

# Required software

* [Space Caps v9](https://www.itu.int/en/ITU-R/software/Pages/spacecap.aspx): required to create the necessary .mdb file so submit to ITU. **NOTE:** the aplication runs only under Windows.

# Preparing the MDB file
* Start Space Caps, the application looks like the following screenshot.

[[Images/preparing_api/initialpage.png|Space Caps initial screen]]

* Select the **API** tab and click on **New Notice**

[[Images/preparing_api/newapi.png|New API]]

* The following screen will show up:

[[Images/preparing_api/api1stscreen.png|API 1st screen]]

The important fields to consider are:
  * **Date**: this is the date of creation (the current day is usually fine)
  * **A1f1.Notifying administration**: this is the code of the national administration (your country) used to file this application to ITU
  * **Administration Serial Nbr**: this is an _optional _field identifying your application. Leave blank if unknown.
  * **Geostationary / Non Geostationary Satellite network**: this specifies the type of satellite network in the filing. Typically this is a Non Geostationary network.
  * **Notice intended for**: this specifies what is the purpose for this API. Usually this is a new appliction (_Add_) but you can also modify (_Mod_) or suppress (_Sup_) an existing API. In the latter two cases, you have to insert the API number in the fiels **BR Identification No. of the Satellite Network to be Modified**.

* If you selected to add a new satellite network, a window like the following one will show:

[[Images/preparing_api/newnetwork.png|New Network]]