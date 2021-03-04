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
  * **Orbital Plane id**: identifier for the orbits. Start from 1 and increment per each orbit added.
  * **4a. Inclin Angle**: orbital plane inclination with 1 single decimal digit.
  * **4b. Satellites in the plane**: number of satellites used per orbital plane. Set to 1 if you are filing for a single satellite.
  * **4c. Period ddd**: orbital period in days (max 3 digits). For LEO set to 0.
  * **4c. Period hh**: orbital period in hours (max 2 digits). Considering an orbit with a 98 minutes period, set the field to 1.
  * **4c. Period mm**: orbital period in minutes (max 2 digits). Considering an orbit with a 98 minute meriod, set the field to 38.
  * **4d. Apogee**: orbit apogee in kilometers. The number is expressed in engineering notation with the power of 10 set in field **4d. apog exp**. For a 780 km apogee, set the field to 780.
  * **4d. Apog exp**: orbit apogee exponent, expressing the power of 10 of the apogee. For a 780 km apogee set the field to 0.
  * **4e. Perigee**: orbit perigee in kilometers. The number is expressed in engineering notation with the power of 10 set in field **4d. perig exp**. For a 599 km perigee, set the field to 599.
  * **4d. perig exp**: orbit perigee exponent, expressing the power of 10 of the perigee. For a 599 km perigee set the field to 0.
  * **4f. Minimum Altitude**: minimum altitud for which the satellite can still be considered operational. This is a consideration from the satellite operator: 100 km (example) can be used to show that the satellite can be considered operational till de-orbiting. The number is expressed in engineering notation with the power of 10 set in field **4f. Min Alt exp**. For a 100 km altitude, set the field to 100.
  * **4f. Min Alt exp**: minimum altitude exponent, expressing the power of 10 of the perigee. For a 100km minimum altitude set the field to 0.

6. After all the fields have been selected, scroll the orbital information tab to the right, the following one will show:

[[Images/preparing_api/newnetwork2.png|New Network orbit]]

The important fields to consider are:
  * **4m. space station uses sun-synchronous orbit**: select _yes_ or _no_ depending on the dsired orbit.
  * **4n. local time reference**: select _A_ in case the orbit has an LTAN or _D_ in case of LTDN. This field is compulsory of _yes_ in answered in field **4m** otherwise it can be ignored.
  * **4o. local time HH:mm:ss**: local time of the ascending / descending node. This field is compulsory of _yes_ in answered in field **4n** otherwise it can be ignored.

7. Now click on the Beam button at the top, this will allow to add communication channels to the filing. A Beam is a communication chanel (uplink or downlink) specific to a certain satellite application. Certain satellites employ different channels on different bands (telemetry downlink in UHF and payload downlink in X-band) but also might have multiple channels in the same band (primary TT&C uplink and secondary TT&C uplink and transponder uplink). Separate every service into a separate channel to simplify the process. The following one will show:

[[Images/preparing_api/beam1.png|New beam]]

The important fields to consider are:
  * **B2. Beam type**: select if the current communciation channel is used for transmission or reception.
  * **B1a. Beam Designation**: this is a user-friendly beam name (_uplink_ or _downlink_ as an example).
  * **B3a1. Maximum Isotropic Gain**: the maximum antenna gain for this beam specified in dBi.
  * **B3c1 Co-planar Radiation pattern id**: here a "standard" antenna pattern can be selected. Clicking on the botton allows to open a window listing standard patterns. In case of an omni-directional antenna, please select pattern id _609_ or _610_ (no difference between them). If the antenna used has a specific pattern (patch or high-gain antenna, for example), select field **B3c1. Pattern in the form of equations/diag. See Attach no**. 
  * **B3c1. Pattern in the form of equations/diag. See Attach no**: this field allows to insert an annex number (incremental number identifying all anexes to this filing). A window will open to specify the attachment type and name.

8. Now click on the **B4a. Orbital link**: the following window will show:

[[Images/preparing_api/beam2.png|Orbital link]]

  * Ensure the checkbox **The current beam operates with all satellites in all orbits** is checked if this is appropriate for your configuration. For a filing for a single spacecraft, this is the case.
  * Clock Close and go back to the previous page.

9. Now click on the Group button at the top of the page. This page is used to further configure each beam present in the filing. The following window will show:

[[Images/preparing_api/group1.png|Beam group]]

The important fields to consider are:
  * **C4a. Cls Stn**: Select _EA Earth Station in the Amateur Service_ as this satellite operates in the amateurs service. It is important to ensure this value matches with the service on the ground network associated to this transmission.
  * **C4b. Nat Serv**:  Select _CP Station Open to Public Correspondance** as every service in the amateur service has to be public and usable by any amateur radio operator. The channel being described here is meant for telemetry downlink and, as such, it has to be public. The same applies to all other public services (like a transponder uplink or downlink) but it would not apply to the TT&C uplink since that one has to be private (select _CV Station open exclusively for correspondance of a private agency_).
  * C6. **Polarisation**: select the antenna polarisation used by the beam. _Linear_ polarisation is the most common case. The selection of linear polarisation requires also the selection of a polarisation angle. Considering satellites with limited attitude control, any value would be OK (like 0). _CR Circular Direct Polarisation_ refers to a right-handed polarisation while _CL Circular Indirect Polarisation_ refers to left-handed polarisation. _M Mized Polarisation_ refers to an antenna having a mixed polarisation in the operational beam, such as an omni-directional antenna doing circular polarisation (having thus linear polarisation in certain directions due to the limited axial ratio).
  * **C8f1. Space Station E.I.R.P.**: this fiels should contain the EIRP calculated as the maximum antenna gain plus the maximum output power in dBW.
  * **C11a. Service Area**: this field encodes the area in which this beam would be active. Clicking on the magnifier button allows to select one (or more) areas where the service would be active. FOr services active all over the world (like typical amateur satellites) select _XAA Shared throughout the world_.

10. Now click on the General Characteristics button, the following window will show:

[[Images/preparing_api/group2.png|Beam general characteristics]]

The important fields to consider are:
  * **A2b. Period of validity**: this field specifies for how many years this filing will be valid (from the date of its publication). If the satellite has a short lifetime, a short period of validity will make sure, with no effort, that the filing is suppressed after the satellite stop operating. Launch delays could, for example lead to a longer period of validity. The maximum is 7 years.
  * **A3a. Operating Administration or Agency**: this field identifies which institution (under the notifying administration, so it is country-specific) is going to operate the satellite.
  * **A3b. Responsible Administration**: this is the administration / agency under which the operating administration or agency is operating. This field depends on the notifying administration, so it is country specific).
  * Selct to which bean or goup of beams this settings apply to: they might be specific to one (or more) beam(s) or be applicable fo rthe whole filing. If they are applicable for the whole filing, specify _Apply to all groups in this notice_.

10. Click on the Emissions button, the following window will show:

[[Images/preparing_api/emissions1.png|Emission panel]]

The important fields to consider are:
  * **C7a. Designation of Emissions**: this is the [emissions designator](https://www.itu.int/en/ITU-R/terrestrial/workshops/wrs12/Miscellaneous/Appendix1.pdf). The first 4 fields are compulsory while the last two are optional.
  * **C8a1/C8b1. Maximum Peak Power**: maximum peak power used for this beam. This is just the emitted power, not the EIRP.
  * **C8a2/C8b2. Maximum Power Density**: maximum power divided by the necessry bandwidth (not the channel bandwidth) in dB

[[Images/preparing_api/Carrier1.png|Carrierpanel]]

[[Images/preparing_api/frequencies1.png|Frequency panel]]

[[Images/preparing_api/attachment1.png|Attachmentpanel]]

[[Images/preparing_api/EarthStation1.png|Earth Station panel]]

Under the _Edit_ menu, select _New Assoc Earth Station_ to create a new Earth station.

[[Images/preparing_api/EarthStation2.png|Earth Station panel]]