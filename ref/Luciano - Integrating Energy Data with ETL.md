|     | Integrating        |           |           | Energy         |     | Data           | with   | ETL    |       |       |
| --- | ------------------ | --------- | --------- | -------------- | --- | -------------- | ------ | ------ | ----- | ----- |
|     |                    |           | Lu´?s     | Luciano        | and | Paulo Carreira |        |        |       |       |
|     | Instituto Superior | T´ecnico, |           | IST Taguspark, |     | Av. Prof.      | Cavaco | Silva, | Tagus | Park, |
|     |                    |           | 2780-990, | Porto-Salvo,   |     | Portugal,      |        |        |       |       |
{luis.luciano,paulo.carreira}@ist.utl.pt
|     | Abstract. | In spite         | of  | the huge | amount        | of energy | information |        | that is |     |
| --- | --------- | ---------------- | --- | -------- | ------------- | --------- | ----------- | ------ | ------- | --- |
|     | shared by | cross-functional |     | areas    | of companies, |           | they aren’t | taking | better  |     |
decisionstowardsenergysaving.Basedontheexistingliterature,energy
managementsystemsanddatawarehousearchitecturesforenergyman-
|     | agement, | a research | model | identifies | several | problems |     | that affect | intelli- |     |
| --- | -------- | ---------- | ----- | ---------- | ------- | -------- | --- | ----------- | -------- | --- |
gentbuildingdataintegration.Theaimofthisarticleistopointseveral
|     | complexity | factors | that | affect | energy | and building | data | integration | and |     |
| --- | ---------- | ------- | ---- | ------ | ------ | ------------ | ---- | ----------- | --- | --- |
presentasolutionthatcouldeasetheintegrationprocessandappliedin
|     | different              | environments   |             | to conform  | with       | different  | business    | requirements. |            |     |
| --- | ---------------------- | -------------- | ----------- | ----------- | ---------- | ---------- | ----------- | ------------- | ---------- | --- |
|     | To achieve             | it, is         | defined     | a generic   | prototype, |            | which       | can help      | to define  |     |
|     | Extract-Transform-Load |                |             | processes   | in         | building   | and energy  | management    |            |     |
|     | contexts.              | The prototype  |             | is intended |            | to ease    | the process | of            | extracting |     |
|     | and transforming       |                | building    | and         | energy     | data by    | integrating | specific      | ETL        |     |
|     | modules                | to an existent |             | ETL tool.   |            |            |             |               |            |     |
|     | Keywords:              | Data           | Warehouse,  |             | Energy     | Management |             | Systems,      | Extract-   |     |
|     | Transform-Load,        |                | Intelligent | Buildings.  |            |            |             |               |            |     |
1 Introduction
Business data analytics is becoming a key tool for managing nearly any kind of
business enabling for instance analysing customer profitability, asset optimiza-
| tion | and operation    | analysis |         | to identify  | cost-reduction |         | opportunities |      | [1].      |     |
| ---- | ---------------- | -------- | ------- | ------------ | -------------- | ------- | ------------- | ---- | --------- | --- |
|      | Data integration |          | assumes | an important |                | role in | business      | data | analytics | be- |
cause it is responsible for combining multiple and heterogeneous sources of data
(which may reside in different locations) and store them under a global schema,
giving a unified view over that data. The main goal of this process is to help ex-
tractingknowledgethatisscatteredindifferentdatasources[2].Nowadays,data
integrationhasbeensuccessfullyappliedinseveraldomains,helpinghealthpro-
fessionals to extract valuable information from different medical records, man-
agingpersonalinformationoreveneasingthedatamigrationprocessintelecom
| providers | [3,4,5].              |     |        |     |             |          |     |          |               |     |
| --------- | --------------------- | --- | ------ | --- | ----------- | -------- | --- | -------- | ------------- | --- |
|           | Given the exponential |     | growth | of  | Intelligent | Building |     | we think | that business |     |
analyticsshouldbeappliedtobuildingmanagementaswell.Therefore,building
data should also be integrated, to ease the process of decision making and iden-
tify optimization opportunities among which, energy saving is chief. To achieve

that,buildingdatamustbecollectedandconsolidated,analysedandaggregated
in proper formats (such as reports) allowing the drilling and mining of build-
ing data. Combining data in this way is crucial for example to understand the
energetic behaviour of a building and to clarify the relation of each device and
| appliance | to  | energy consumption. |     |     |     |     |
| --------- | --- | ------------------- | --- | --- | --- | --- |
ThispaperaddressestheurgentneedofintegratingIntelligentBuildingdata
toidentifypossibleenergysavingsandimprovementsintheenergeticbehaviour
of a building. Monitoring and analysis of building performance is a key mech-
anism to profile consumption patterns, to detect abnormal energy use and to
reduce energy consumption. This document is organized into five sections. Af-
ter the introductory section, Section 2 explores the different types of Intelligent
Building data and the underlying complexity of integration this type of data.
Section 3 details the Extract, Transform and Load (ETL) process which is re-
sponsible for integrating data in a global unified schema and also the pros and
consofapplyingETLmethodologiesinaenergyandbuildingdomain.Section4
presents a prototype that integrates an ETL tool with protocols and standards
of Intelligent Buildings and the advantages of this synergy, Section 5 presents
| some | conclusions | about this | work. |     |     |     |
| ---- | ----------- | ---------- | ----- | --- | --- | --- |
| 2    | Intelligent | Buildings  | Data  |     |     |     |
TheconceptofIntelligentBuildings(IB)isrelatedwiththeusageofInformation
Technology in building operations to face the progressive demand of comfort
environment, the requirements for occupant control of the environment and the
reductionofenergyusage[6].Furthermore,IBarealsoconcernedwithpreserving
the surroundings of the facilities and enhancing building operations to reduce
| energy | consumption | and environmental |           | impact [7]. |     |     |
| ------ | ----------- | ----------------- | --------- | ----------- | --- | --- |
| 2.1    | Sources     | of Intelligent    | Buildings | Data        |     |     |
An IB encompasses several site-specific systems that control well defined ar-
eas and aspects of a building. An Energy Management Systems (EMS) aims at
identifying energy-savings opportunities through continuous monitoring of en-
ergy consumption and equipments. Building Management System (BMS) which
hastocontrolandmonitormechanicalandelectricalequipmentsofabuilding[7].
Theintegrationofmultiplesdatasourcesiscrucialforenergyandbuildingman-
agement,whichgiveaccurateinformationaboutthelocationandtimeofenergy
usage [8,9]. It is possible to categorize the types of information that are needed
to perform an energy analysis, a detailed list of each data source is depicted in
Table 1.
|     | – Building | Structure,       | refers to the   | type of building,     | the internal     | infrastruc- |
| --- | ---------- | ---------------- | --------------- | --------------------- | ---------------- | ----------- |
|     | ture       | and the physical | layout details. | To understand         | the energy       | consump-    |
|     | tion       | in the building  | we have         | to break up different | areas physically | (i.e.,      |
spacebreakdownandfunctionality)toprofiletheenergyforeachlocation.

| External | Sources |     | Type | of information |     |     |     | Data | Source Format |
| -------- | ------- | --- | ---- | -------------- | --- | --- | --- | ---- | ------------- |
Energy Management SystemContinuous monitoring of energyEMS specific soft-
| (EMS) |     |     | consumption. |     |     |     |     | ware |     |
| ----- | --- | --- | ------------ | --- | --- | --- | --- | ---- | --- |
Automated Meter ReadingRead,tranportandstoremeteren-AMR, AMI specific
| (AMR),         | Advanced | Meteringergy |     | data. |     |     |     | software |     |
| -------------- | -------- | ------------ | --- | ----- | --- | --- | --- | -------- | --- |
| Infrastructure |          | (AMI)        |     |       |     |     |     |          |     |
Building Management SystemsControl and monitor buildingStandard Protocol
(BMS), Building Automationequipments(e.g. HVAC, Lighting(e.g. BacNet, Lon-
System (BAS) System, Fire protection system). Works). Proprietary
|     |     |     |     |     |     |     |     | Software | (e.g. TAC |
| --- | --- | --- | --- | --- | --- | --- | --- | -------- | --------- |
|     |     |     |     |     |     |     |     | Vista,   | Metasis). |
Computer-aided Facility Man-Supports operational managementCAFM specific soft-
| agement | (CAFM) |     | and        | activities | related      | with     | Facilityware |     |     |
| ------- | ------ | --- | ---------- | ---------- | ------------ | -------- | ------------ | --- | --- |
|         |        |     | Management |            | (FM).        | Provides | func-        |     |     |
|         |        |     | tional     | space      | information. |          |              |     |     |
Building Information ModelProvides information about build-gbXML, ifcXML
| (BIM) |     |     | ing | envelope. |     |     |     |     |     |
| ----- | --- | --- | --- | --------- | --- | --- | --- | --- | --- |
Organizational Information InformationabouttheorganizationDatabase Man-
|     |     |     | andthewayitisstructuredtoper-agement |     |                  |     |     |        | System |
| --- | --- | --- | ------------------------------------ | --- | ---------------- | --- | --- | ------ | ------ |
|     |     |     | form                                 | the | core activities. |     |     | (DBMS) |        |
Energy Pricing Data Information about tariffs from dif-Paper form (non-
|     |     |     | ferent | energy | service | providers. |     | structured | data) |
| --- | --- | --- | ------ | ------ | ------- | ---------- | --- | ---------- | ----- |
Billing Information Keep record of information aboutPaper form, Billing
|     |     |     | energy | expenditures |         | (i.e. | energyInformation |       | System |
| --- | --- | --- | ------ | ------------ | ------- | ----- | ----------------- | ----- | ------ |
|     |     |     | cost,  | taxes,       | billing | date) |                   | (BIS) |        |
Weather Data Provides information about cli-Provided by weather
|     |     |     | matic | conditions    |     | in the | facilitiesstations |        | connect to      |
| --- | --- | --- | ----- | ------------- | --- | ------ | ------------------ | ------ | --------------- |
|     |     |     | and   | surroundings. |     |        |                    | the    | BMS or from ex- |
|     |     |     |       |               |     |        |                    | ternal | sources.        |
Table 1. Set of External Sources which include several Intelligent Building Systems
that must be aggregated into a global schema. The provided information will ease the
process of Intelligent Building data analysis by exploring data according to different
dimensions.
|     | – Operational | Data, refers | to  | data | that has | a direct | relation | with | the busi- |
| --- | ------------- | ------------ | --- | ---- | -------- | -------- | -------- | ---- | --------- |
nessprocess,withthespace,theoccupantandhowtheyperformtheircore
activities.Thisisimportantsothatenergyusecanbetracedtoactivities.
|     | – Commissioning | data          | provides      | details   | about    | the        | operation   | of      | IB data sys-  |
| --- | --------------- | ------------- | ------------- | --------- | -------- | ---------- | ----------- | ------- | ------------- |
|     | tems, showing   | temperature,  |               | pressure  | levels   | and        | setpoints,  | helping | to de-        |
|     | termine         | the cause off | peak-demands  |           | and      | abnormal   | situations. |         |               |
|     | – Sensor data   | captures      | environmental |           | and      | occupancy  | data        | related | with the      |
|     | information     | that can      | be measured   |           | using    | sensors    | (luminance  |         | sensors, oc-  |
|     | cupancy         | sensors).     |               |           |          |            |             |         |               |
|     | – Equipment     | status data   | is            | essential | to fully | understand |             | the     | energetic be- |
haviourofabuilding.Equipmentsmaybegroupedasastand-alonedevice

oroperateasasystem(e.g.HVAC).Eachdeviceasaspecificelectric-load,
anassociateactivity(e.g.airconditioning,lighting)andaworkingperiod.
Accordingly IB data integration is an activity that gives support to En-
ergy Management (EM) and Facility Management (FM). A building should be
understood as a whole system and the interaction of each system to energy con-
sumption and building maintenance must be defined. Then, building data must
be correlated, aggregated according to different dimensions and hierarchies in
order to process and analyse information.
2.2 Complexity of Intelligent Buildings Data
ThereareintricatefactorsthataffecttheintegrationofIBdatamakingitharder
toprovideanhomogeneousandunifiedview.Thedataintegrationinthiscontext
is hindered mainly due to:
– Heterogeneity of data sources. As explained before, the information re-
quired in IB comes from different sources. The buildings, devices, occu-
pants, external factors such as weather conditions have to be brought
together. This variety of sources requires the communication with sev-
eralexternalsourcesinordertoextractusefulknowledge.IBdatasources
presentdataindifferentdatastructures(structured,semi-structured,non
structured),withdifferentsamplingperiods(datathatisconstantlybeing
updated such as energy information provided by meters and data that is
most likely not to change like building information).
– Datastorage.IBdataisstoredindatabasesofproprietarysystemsknown
as “informational silos”, which makes it harder to extract and access in-
formation.
– The amount of data produced by external sources systems is often very
large, since energy meters are constantly performing readings of energy
consumption.
– Mapping problems. Due to the heterogeneity of data sources more efforts
are need for schema matching (to identify that different schemas share
similar semantics) and for schema mapping (performing transformations
to integrate different schemas).
– Data Quality. In the IB context the quality of the information provided
reliesheavilyintheaccuracyofsystemsanddevices(e.g.accuracyofdata
acquisition meters, sensors) and also to his fault tolerance capacity (e.g.
communication losses with meters causes the storage of incorrect energy
values).
– Large Data Models. The source data models are frequently very large
due to the number of entities and instances requiring an additional effort
to integrate these sources. Moreover, the documentation is often poor or
absent.
– Organization-dependent data. In this context some information is hard
to infer because is not explicitly stored in any system. This knowledge is

stored and shared by the people that compose that organization and is
not stored in any physical format.
Nevertheless, collecting, archiving and analysing energy and building data
requires significant computational resources with the ability of processing and
analysis,makingthisacostlyandcumbersometaskandusuallytheinformation
providedtotheend-userisverydifficulttointerpret[10].ForthatreasontheIB
data integration and data analysis is currently an handcraft process carried out
by energy and building managers. Moreover, energy and building management
systems are populated with inaccurate and outdated information leading to a
distortedperceptionofthesystem’sperformanceandtoincorrectdecisions[11].
3 Extract, Transform and Load
Building and energy data must be stored and integrated with a global unified
schema enabling an easy access to information to specific users. This data can
be integrated into a Data Warehouse (DW) which is a repository of informa-
tioncollectedfrommultiplesourcesandintegrated[12].ThemaingoalofaDW
is supporting data analysis and decision-making, making information easily ac-
cessible and present information in a way that is consistent with the business
requirements while being flexible and resilient to changes [13,14]. A DW is pop-
ulated by integrating data from different sources which has to be cleaned, con-
verted and conformed to fit in the DW schema [12]. Extraction, Transformation
and Loading (ETL) processes play an important role, populating and assuring
the data quality of the DW. ETL processes are responsible for: extracting data
from operational source systems, transforming data which includes integrating
it, checking for inconsistencies and assuring the data accuracy to meet business
requirementsandfinallyfortheloadingstage,whichisaccountablefordelivering
information to the data presentation area [15,16], as depicted in Fig. 1. They
control the loading and refreshment of the new data [15].
Nevertheless,ETLismorethanloadingdatafromtheoperationalsourcesys-
tems to the data presentation area. ETL processes are responsible for enforcing
data quality and consistency, conforming and for mapping data from different
data sources.
3.1 Challenges of ETL
To design ETL processes it is important to define the system requirements, to
identifythedatasourcesandtheDWschemaanddeterminethesetoftransfor-
mations that are needed for the project. The complexity factors of developing
ETL process for building operations are due to difficult access to data sources,
datasourcecharacteristicsandlackofareferencemodel.Difficultaccesstodata
sourcesisrelatedwiththelackofdriversforIBprotocolsandwiththeexistence
of undocumented energy data models. Heterogeneous data sources have differ-
entcharacteristics,therearereal-timedatasources(thatrequirereal-timeETL)

Fig.1.OverviewofanETLsystemtopopulateaDW.Theextractionfromstructured,
semi-structuredandunstructureddatasources,thetransformationandtheloadingstep
| to a | centralized | model | (adapted | from | [16]). |     |     |     |     |     |
| ---- | ----------- | ----- | -------- | ---- | ------ | --- | --- | --- | --- | --- |
anddataqualityissuesduetointermittentdatasources(metersandequipments
that disconnect). The lack of a reference integrated model, means that data has
to be integrated against a model that no one knows how to build it (no such
model has been proposed until now). Moreover, autonomous and heterogeneous
data should be integrated in an uniform way and consolidated through the data
cleaning activity to assure data quality. Poor data quality as a strong impact in
enterprise strategies, because the foundations of his success and of the process
of decision-making relies heavily on this data [17]. Therefore, several authors
consider that energy and building data quality must be evaluated in terms of
| validity, | accuracy, |          | completeness |         | and timeliness |     | [18,17]. |            |             |     |
| --------- | --------- | -------- | ------------ | ------- | -------------- | --- | -------- | ---------- | ----------- | --- |
|           | The ETL   | activity | is           | crucial | for designing  |     | a DW     | for Energy | Management. |     |
This activity replaces the manual task of analysing and correlating energy data,
which is very difficult and error prone since the amount of information is large
and heterogeneous.
3.2 Advantages of using ETL to integrate intelligent building data
ThereareseveralreasonsforusinganETLtooltointegrateheterogeneousenergy
data sources.
Data Source abstraction, eases the process of creating an ETL transforma-
|     | tion because | data | can | be handled |     | and accessed |     | in a uniform | way. There | are |
| --- | ------------ | ---- | --- | ---------- | --- | ------------ | --- | ------------ | ---------- | --- |
severalfactorsthatdepicttheadvantagesofusinganETLtooltoeffectively
|     | integrate  | energy | data:              |             |                      |          |           |                    |               |     |
| --- | ---------- | ------ | ------------------ | ----------- | -------------------- | -------- | --------- | ------------------ | ------------- | --- |
|     | – Logic    | access | to                 | data is     | location-independent |          |           | and implementation |               | in- |
|     | dependent. |        | The                | abstraction |                      | level    | hides the | complexity         | of extracting |     |
|     | data       | and    | the location       |             | of the               | data     | source,   | the developer      | just needs    | to  |
|     | focus      | in     | the transformation |             |                      | process. |           |                    |               |     |

– Sincethearchitectureissource-independent,rawdatacanbehandled
in a generic way because it is independent of the extraction process.
Providesauniformaccesstodatasourcesinacommonrepresentation.
– Connectivity, provides connection with a wide range of source sys-
tems (from relational databases, XML files among other formats).
This feature is important because it transforms heterogeneous data
into primary data, which is easier to manipulate.
Declarative transformations, with this paradigm it is only required to ex-
pressthelogicofthetransformationwithoutdescribingtheentireexecution
flow.
– Algorithms are chosen based in the context conditions that can be
modified, allowing the solution to evolve to face new demands.
– The strategy to implement a transformation is defined through the
specific context. For each transformation it is necessary to evaluate
the best algorithm to face the context characteristics.
– Improve scalability, it is possible to use computing techniques to im-
prove the transformation process, for instance using parallelism, par-
titioning or clustering.
Re-usability, sinceETLprocesscanbedisaggregatedintoloosely-coupledcom-
ponents it is possible to modify and reuse ETL components to fit in new
solutions.
– Domainspecificityislow,whichmeansthatETLtransformationscan
evolvetosolveotherproblemsindifferentdomains.Easestheprocess
of reproducing a new ETL solution.
– Modularity, allows the separation and recombination of ETL compo-
nents. Reduces complexity and increases the flexibility of creating an
ETL transformation.
– Extensibility,allowstheextensionandcreationofnewfunctionalities.
Since ETL is a wide explored area and several ETL tools are open-
sourcesolutionsitisnaturaltotakeintoconsiderationfuturegrowth.
Explicit knowledge, fruitful information about ETL process is easily stored
and transmitted. It is focused on the “essential” data.
– EasytounderstandandcontrolETLtransformations,theuserdoesn’t
need to concern with implementation tasks.
– Business-oriented, it is possible to evaluate only the business logic, to
identifytransformationrulesandconstraints,determinetheexecution
flow and necessary steps to complete a transformation.
4 Prototype
To validate our ideas we implemented an ETL data flow using an open-source
ETL tool (Pentaho Data Integration - Kettle1) to create a set of extra-features
1 http://kettle.pentaho.com/

thatallowsthecommunicationwithstandardsandprotocolsofintelligentbuild-
ings. Keetle consists of an ETL engine and GUI applications that allows the
developer to define data integration process using jobs and transformations.
Toextractdatafrombuildingmanagementandenergymanagementsystems
there are two possible solutions: (1) build a specific data extraction software
that must interact with each data source, (2) create data source adapters for
an ETL tool that share some features (such as similar API, similar metadata
format, among others) allowing the developer to focus only in the extraction
process. The first option present several drawbacks, which makes this solutions
infeasible to integrate building data. With specific extraction software there is
noabstractionlevelbetweenthetransformationandthedatasourceinthatway
the extraction driver must be embedded in the software, on the other hand the
missing extensibility affects the flexibility since is not possible to add or modify
a component to address a specific business need [19].
Fig.2. Example of a Kettle transformation step. (1) Presents the input step: KNX
Plugin which is responsible for connecting with KNX devices and read their status.
AfterthisstepdataissavedinaDatabasethatstoresthestatusofeachKNXdevice.
(2) Depicts a transformation that reads the values of several energy meters (running
Mbus protocol) and performs the sum of all energy meters.
We propose to implement a module with drivers for extracting data from
energy and building data sources. The prototype already has a connection with
anAutomatedMeterReading(AMR)systemwhichisresponsibleforcollecting,
transporting and storing energy meter data from different types of meters (elec-
tricity, gas, heat) and with building control standards (e.g. KNX2) to verify the
status of sensors and actuators to evaluate the operation of building manage-
ment equipments, such as lighting, shutters, HVAC systems [20]. Using this two
drivers it is possible to correlate energy consumption in a specific period with
the weather conditions, which can reveal abnormal energy consumption (e.g. to
studyhowenergyconsumptionbehaveswithhightemperaturesandhighillumi-
nancevalues).ThetransformationscenariodepictedinFig.2canbedisaggregate
2 http://www.knx.org

into two transformations, the first connects a KNX weather station to read the
lux, temperature and humidity levels and stores this information in a database
withatimestamp.ThesecondtransformationconnectsaMbus3 dataconcentra-
tortoreadthevaluesofeachenergymeter,latertheenergyvaluesarecombined
to calculate the energy consumption in that period (using an aggregator step)
and finally stored in a database. This information will be provided in reports so
| that end-users | could understand |            | how weather | influence  | energy | behaviours. |        |
| -------------- | ---------------- | ---------- | ----------- | ---------- | ------ | ----------- | ------ |
| By integrating | this             | components | of building | management |        | we are able | to di- |
rectly extracted data from devices, sensors, meters and actuators located in any
pointofthebuilding.Thisdirectextractiondecreaseslatencytime,sinceenergy
and building data can be faster modified and loaded to the final schema and
increases the flexibility because data can be cleaned and conformed using the
| available steps | of the Kettle | framework. |     |     |     |     |     |
| --------------- | ------------- | ---------- | --- | --- | --- | --- | --- |
5 Conclusion
Energy management is a fast growing area along with smart grids, smart me-
tering infrastructures and intelligent buildings. Energy managers and building
owners have realized the potential of this area but they are not totally aware of
the fact they are not taking the most of these systems: they have a lot of infor-
mation but little knowledge about their energy consumption. Thus, integration
| of energy | data is of utmost | importance. |         |          |         |                   |     |
| --------- | ----------------- | ----------- | ------- | -------- | ------- | ----------------- | --- |
| Nowadays  | data warehousing  |             | and ETL | are very | popular | tools in business | an- |
alytics to effectively integrate data residing in different data sources. However
these tools have not yet been adopted to energy management and more specifi-
| cally to integrate | energy-related  |     | data.   |         |                 |          |     |
| ------------------ | --------------- | --- | ------- | ------- | --------------- | -------- | --- |
| The aim            | of this article | has | been to | discuss | the superiority | of using | ETL |
tools to integrate energy data. We presented a prototype ETL implementation
that extracts data directly from building management and energy management
systems. The solution is highly modular and isolates the data transformation
logicfromtheprocessofcommunicatingwithmeters,sensorsandactuatorssince
it reduces the number of steps in the communication and allows the interaction
| of other steps | in the extracted | data | because | the steps | are | loosely-coupled. |     |
| -------------- | ---------------- | ---- | ------- | --------- | --- | ---------------- | --- |
Theadvantagesofthissolutionscomparedtobuildupaspecificsoftwarefrom
scratchare:flexibilitytocreatedifferentstepsbasedinminormodificationswith
minoreffort,re-usabilitytoreuseexistingcomponentstocreatenewcomponents
and connectivity to interact with a multiplicity of source systems. We expect
the results of this work to contribute to streamline the engineering practice
concerning data warehouse projects in energy contexts and integrating energy-
| related data | sources. |     |     |     |     |     |     |
| ------------ | -------- | --- | --- | --- | --- | --- | --- |
3 http://www.m-bus.com/

References
1. R.Kohavi,N.Rothleder,andE.Simoudis,“Emergingtrendsinbusinessanalytics,”
| ACM, | vol. 45, | pp. 45–48, | Aug. | 2002. |     |     |     |     |     |     |
| ---- | -------- | ---------- | ---- | ----- | --- | --- | --- | --- | --- | --- |
2. M. Lenzerini, “Data integration: a theoretical perspective,” in Proceedings of the
| 21st ACM   | SIGMOD-SIGACT-SIGART |     |       |      |       | symposium | on  | Principles | of database | sys- |
| ---------- | -------------------- | --- | ----- | ---- | ----- | --------- | --- | ---------- | ----------- | ---- |
| tems, (New | York,                | NY, | USA), | ACM, | 2002. |           |     |            |             |      |
3. Y. Cai, X. Dong, A. Halevy, J. Liu, and J. Madhavan, “Personal information
managementwithsemex,”inProceedingsofthe2005ACMSIGMODinternational
| conference | on  | Management |     | of data, | (New | York, | NY, USA), | ACM, | 2005. |     |
| ---------- | --- | ---------- | --- | -------- | ---- | ----- | --------- | ---- | ----- | --- |
4. H. Agrawal, G. Chafle, S. Goyal, S. Mittal, and S. Mukherjea, “An enhanced
| extract-transform-load |     |     | system | for | migrating | data | in telecom | billing,” | in  | Proceed- |
| ---------------------- | --- | --- | ------ | --- | --------- | ---- | ---------- | --------- | --- | -------- |
ingsofthe2008IEEE24thInternationalConferenceonDataEngineering,(Wash-
| ington, | DC, USA), |     | IEEE Computer |     | Society, | 2008. |     |     |     |     |
| ------- | --------- | --- | ------------- | --- | -------- | ----- | --- | --- | --- | --- |
5. L.Rokach,O.Maimon,andM.Averbuch,“Informationretrievalsystemformed-
| ical narrative |     | reports: | Flexible | query | answering |     | systems,” | 2004. |     |     |
| -------------- | --- | -------- | -------- | ----- | --------- | --- | --------- | ----- | --- | --- |
6. J.Wong,H.Li,andS.Wang,“Intelligentbuildingresearch:areview,”Automation
| in Construction,     |     | vol. | 14, pp. | 143–159,     | Jan.     | 2005. |              |       |     |     |
| -------------------- | --- | ---- | ------- | ------------ | -------- | ----- | ------------ | ----- | --- | --- |
| 7. SMART-ACCELERATE, |     |      |         | “Intelligent | building |       | technology,” | 2008. |     |     |
8. H. Gokce, D. Browne, K. Gokce, and K. Menzel, “Improving energy efficient op-
| eration | of buildings |     | with wireless |     | IT systems,” |     | 2009. |     |     |     |
| ------- | ------------ | --- | ------------- | --- | ------------ | --- | ----- | --- | --- | --- |
9. D. Fong and A. Schurr, Information Technology for Energy Managers, ch. Rela-
| tional Database |     | Choices | and | Design, | pp. | 255 – | 263. Fairmont |     | Press, 2004. |     |
| --------------- | --- | ------- | --- | ------- | --- | ----- | ------------- | --- | ------------ | --- |
10. X. Li, “Classification of energy consumption in buildings with outlier detection,”
| IEEE Transactions |     |     | on Industrial | Electronics,vol.57,no.11,pp.3639–3644,2010. |     |     |     |     |     |     |
| ----------------- | --- | --- | ------------- | ------------------------------------------- | --- | --- | --- | --- | --- | --- |
11. D.Silva,“Adataminingframeworkforelectricityconsumptionanalysisfrommeter
| data,” | IEEE | Transactions |     | on Industrial |     | Informatics, | vol. | 7,  | no. 3, pp. 399–407, |     |
| ------ | ---- | ------------ | --- | ------------- | --- | ------------ | ---- | --- | ------------------- | --- |
2011.
| 12. W. Inmon, | Building |     | the Data | Warehouse. |     | John | Wiley & | Sons, | 2005. |     |
| ------------- | -------- | --- | -------- | ---------- | --- | ---- | ------- | ----- | ----- | --- |
13. J.HanandM.Kamber,DataMining:conceptsandtechniques.MorganKaufmann,
2006.
14. R. Kimball and M. Ross, The Data Warehouse Toolkit: The Complete Guide to
| Dimensional |     | Modeling. | John | Wiley | & Sons, | 2002. |     |     |     |     |
| ----------- | --- | --------- | ---- | ----- | ------- | ----- | --- | --- | --- | --- |
15. P.Vassiliadis,“Asurveyofextract-transform-loadtechnology,”InternationalJour-
| nal of Data | Warehousing |     | and | Mining, | vol. | 5, no. | 3, pp. | 1–27, 2009. |     |     |
| ----------- | ----------- | --- | --- | ------- | ---- | ------ | ------ | ----------- | --- | --- |
16. R.KimballandJ.Caserta,TheDataWarehouseETLToolkit:PracticalTechniques
| for Extracting, |     | Cleaning, | Conforming |     | and | Delivering | Data. | John | Wiley | & Sons, |
| --------------- | --- | --------- | ---------- | --- | --- | ---------- | ----- | ---- | ----- | ------- |
2004.
17. G. Thompson, J. Yeo, and T. Tobin, Web Based Energy Information and Control
Systems,ch.DataQualityIssuesandSolutionsforEnterpriseEnergyManagement
| Applications, |     | pp. 435–446. |     | 2005. |     |     |     |     |     |     |
| ------------- | --- | ------------ | --- | ----- | --- | --- | --- | --- | --- | --- |
18. C. Batini and M. Scannapieco, Data Quality: Concepts, Methodologies and Tech-
| niques. | Springer, | 2006. |     |     |     |     |     |     |     |     |
| ------- | --------- | ----- | --- | --- | --- | --- | --- | --- | --- | --- |
19. M. Awad, M. Abdullah, and A. Ali, “Extending etl framework using service ori-
| ented architecture,” |     |     | Procedia | Computer |     | Science, | vol. 3, | no. 0, | pp. 110–114, | 2011. |
| -------------------- | --- | --- | -------- | -------- | --- | -------- | ------- | ------ | ------------ | ----- |
20. D.Shu,S.Ma,andC.Jing,“Studyoftheautomaticreadingofwattmeterbased
| on image         | processing |       | technology,” |     | in Industrial |     | Electronics | and | Applications. | 2nd |
| ---------------- | ---------- | ----- | ------------ | --- | ------------- | --- | ----------- | --- | ------------- | --- |
| IEEE Conference, |            | 2007. |              |     |               |     |             |     |               |     |
