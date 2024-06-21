# Welcome to the PO-Directory-API wiki

One general remark: The program discussed here is free accessible and usable. 

It was very useful for me when tackling problems which arose during a SAP PI/PO carveout migration project. 

I published it as it might be help someone else facing similar assigments. 

It is directed to experienced SAP PI/PO developers. 

Many of its features evolved out of the needs of the project, so they where implemented and might have run only once or not at all.

Also it was not possible to document all its command line parameters.

Here is an overview on its main use cases:
<p style="box-sizing: border-box; margin: 20px 0px 0px; color: rgb(34, 53, 72); font-family: &quot;72&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(245, 246, 247); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Main branches of the program configured with parameter "process":</p>
Processing option | Description
-- | --
cc | Process CC's (Direct selection of CC)
ccico | Process CC's (Selection via ICO's)
cccount | Process CC's (Count CC's per AE)
ccdel | Deletion of CC's (Selection via ICO's)
ccdeldirect | Deletion of CC's (Direct selection of CC's)
ccdelicolist | Deletion of CC's (Usage of whitelist file)



Warning: You use the program/software it at your own risk.

If not used carefully, it has the potential to:
 - Damage/delete PO Integration Directory artefacts
 - Create many changelists in state open (which might be very undesirable)

It should only be used by someone who is able to analyse the code and make sensible use of its many features.

