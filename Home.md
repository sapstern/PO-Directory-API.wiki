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


<p>These processing options have to be used in combination with other parameters. (Again, be careful)</p>


Warning: You use the program/software it at your own risk.

If not used carefully, it has the potential to:
 - Damage/delete PO Integration Directory artefacts
 - Create many changelists in state open (which might be very undesirable)

It should only be used by someone who is able to analyse the code and make sensible use of its many features.

