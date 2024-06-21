# Welcome to the PO-Directory-API wiki

One general remark: The program discussed here is free accessible and usable. 

It was very useful for me when tackling problems which arose during a SAP PI/PO carveout migration project. 

I published it as it might be help someone else facing similar assigments. 

It is directed to experienced SAP PI/PO developers. 

Many of its features evolved out of the needs of the project, so they where implemented and might have run only once or not at all.

Also it was not possible to document all its command line parameters.

Here is an overview on its main use cases:


| Processing option | Description                                 |
|-------------------|---------------------------------------------|
|cc                 | Process CC's (Direct selection of CC)       |
|ccico              | Process CC's (Selection via ICO's)          |
|cccount            | Process CC's (Count CC's per AE)            |
|ccdel              | Deletion of CC's (Selection via ICO's)      |
|ccdeldirect        | Deletion of CC's (Direct selection of CC's) |
|ccdelicolist       | Deletion of CC's (Usage of whitelist file)  |


These processing options have to be used in combination with other parameters. 
Here is an overview:
|Parameter |Description|
|----------------------------------------------------------|-------------------|
| sourceUrl                                           |Source system URL
| targetUrl                                            |Target system URL
| sourceSystem                         |Replace action source
| targetSystem                         |Replace action target
| businessSystem                       |Obsolete
| isReplaceSystemName                 |Replace source with target (see above)
| sourceUser                           |base64 encoded user:password of source system
| targetUser                           |base64 encoded user:password of target system
| sourceClient                         |Replace SAP client in name source
| targetClient                         |Replace SAP client in name source
| icoSenderPartyID                     |Limit selection to one party specified here e.g EDI
| icoSenderComponentID                 |Limit selection to one component specified here e.g BC_ERP_CLNT_001
| icoInterfaceName                     |Limit selection to one interface specified here e.g Dummy
| icoInterfaceNamespace                |Limit selection to one namespace specified here e.g urn:test:eu
| icoRecParty                          |Limit selection to one party specified here e.g EDI
| icoReplaceSenderSystem               |Replace the sender e.g BC_NEW_SENDER
| icoReplaceReceiverSystem             |Replace the receiver e.g BC_NEW_RECV
| icoReplaceSenderInterface            |Replace the sender interface e.g Dummy_new
| icoReplaceSenderInterfaceNamespace |Replace the sender interface namespace e.g urn:test:eu
| icoIsDownload                        |Download ICO's as XML
| icoIsDelete                          |Delete ICO's
| icoIsCreateFromFile                  |Create ICO's from XML
| icoTouch                             |Update ICO's belonging to changed cc (obsolete)
| icoIsActivate                        |Activate changelist's during processing
| icoCheckAaeName                      |Select only ICO's for a specific AE id eg. ae1
| icoIsChangeAAE = "false"             |Change AE Name from ICO e.g. true/false
| icoNewAeID                           |New AE ID eg. ae4
| icoNewAeHostName                     |New AE name eg. aehost4
| icoCount                             |Count ICO's
| icoIsTouch                           |Update ICO's belonging to changed cc (obsolete)
| icoWhiteListFile                     |Name of Whitelist XML file
| icoIsMoveAeToCentral                 |Move channels od ICO's to cental AE
| icoIsCheckAllCcInactive              |Check if all channels for a given ICO are in state inactive
| icoReplaceAction                   |ICO related replacement of sender component|
| ccCheckAaeName                       |AE name e.g. ae1 
| ccSetInactive                        |Set cc to inactive e.g.true/false
| ccPartyID                            |Limit selection of cc to one party specified here e.g EDI
| ccComponentID                        |Limit selection of cc to one component specified here e.g BC_ERP_CLNT_001
| ccHostChange                         |In CC config add string UNKNOWN to hostname/ip e.g. true/false
| ccID                                 |Limit selection of cc to one cc specified here e.g SOAP_Sender
| ccdelUseWhitelist                    |Deletion of cc's use whitelist for cc's not to be deleted e.g. true/false
| ccIsCopy                             |Copy cc
| bcPartyID                            |Limit selection to one party specified here e.g EDI     
| bcComponentID                        |Limit selection to one component specified here e.g BC_Sender
| isReadonly                   |Do not carry out changes
| changeListID                         |Changes go in this changelist
| isBackwards                |process list in reverse order 
| isAllLogs                  |Log maximum true/false
	
Here is an example of a run configuration:

**java -jar PO-API-0.0.1-SNAPSHOT.jar -process ccico -sourceUser "Basic dXNlcjpwYXNzd29yZA" -targetUser "Basic dXNlcjpwYXNzd29yZA" -sourceUrl http://<pihost>:<port>/ -targetUrl http://<pihost>:<port>/ -ccSetInactive false -isReadonly false -isAllLogs true -icoIsChangeAAE true -ccHostChange false -icoIsActivate true -icoCheckAaeName ae1 -icoNewAeHostName aehost4 -icoNewAeID ae4 -icoCount 3000 -icoIsTouch false**

Warning: You use the program/software it at your own risk.

If not used carefully, it has the potential to:
 - Damage/delete PO Integration Directory artefacts
 - Create many changelists in state open (which might be very undesirable)

It should only be used by someone who is able to analyse the code and make sensible use of its many features.

