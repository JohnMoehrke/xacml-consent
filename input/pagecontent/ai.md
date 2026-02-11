There are various use-cases where a Patient might consent or dissent to various uses of AI. 
1. A patient might consent to use of AI for clinical decision support
2. A patient might deny use of their data for training of AI.
3. A patient might consent to use of their data in de-identified form for training of AI.

For this we look to current identification of [AI as a FHIR Device resource](https://build.fhir.org/ig/HL7/aitransparency-ig/StructureDefinition-AI-Device.html). This Device would be indicated in a Consent when a specific AI system or model is identified in a `Consent.provision.agent.reference` with a `permit` or `deny` provision.

Further we look to [PurposeOfUse Vocabulary](https://terminology.hl7.org/ValueSet-v3-PurposeOfUse.html) to indicate what the reason the AI is giving for accessing data. For example, the PurposeOfUse of `MLTRAINING` is defined for when an AI is looking to train on data. The PurposeOfUse of `TREATDS` is defined for when an AI is looking to provide clinical decision support, or `PMTDS` when AI is looking to provide analysis for payment decisions.

Thus the Patient might be indicated in a Consent authorizing either
a. Generically allowing or denying AI by PurposeOfUse
b. Specifically allowing or denying a specific AI by referencing the Device resource for that AI.

### Allow AI for ML Training

```fsh
* provision.type = #permit
* provision.purpose[+] = http://terminology.hl7.org/CodeSystem/v3-ActReason#MLTRAINING
```

[Allow ML Training](Consent-AllowMLtraining.html)

### Deny AI for ML Training

```fsh
* provision.type = #deny
* provision.purpose[+] = http://terminology.hl7.org/CodeSystem/v3-ActReason#MLTRAINING
```

[Deny ML Training](Consent-DenyMLtraining.html)

### Allow AI for ML Training on De-Identified Data

```fsh
* provision.type = #permit
* provision.purpose[+] = http://terminology.hl7.org/CodeSystem/v3-ActReason#MLTRAINING
* provision.modifierExtension[limit].extension[control].valueCodeableConcept = http://terminology.hl7.org/CodeSystem/v3-ActCode#DEID 
```

[Allow ML Training on De-Identified Data](Consent-AllowMLtrainingOnDeIdentifiedData.html)

This requires an Extension that brings a concept defined in Permission that puts limits on a provision that allows some access. [PermissionRuleLimit Extension](StructureDefinition-permissionRuleLimit.html)

### Allow AI for Clinical Decision Support

```fsh
* provision.type = #permit
* provision.purpose[+] = http://terminology.hl7.org/CodeSystem/v3-ActReason#TREATDS
```

[Allow AI for Clinical Decision Support](Consent-AllowCDS.html)

### Deny AI for Clinical Decision Support

```fsh
* provision.type = #deny
* provision.purpose[+] = http://terminology.hl7.org/CodeSystem/v3-ActReason#TREATDS
```

[Deny AI for Clinical Decision Support](Consent-DenyCDS.html)

### Allow a specific AI for a specific purpose

```fsh
* provision.type = #permit
* provision.purpose[+] = http://terminology.hl7.org/CodeSystem/v3-ActReason#TREATDS
* provision.agent.reference = Reference(Device/AIdevice)
```

[Allow specific AI for specific purpose](Consent-AllowSpecificAIforSpecificPurpose.html)
