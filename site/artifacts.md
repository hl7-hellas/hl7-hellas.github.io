# Artifacts Summary - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* **Artifacts Summary**

## Artifacts Summary

This page provides a list of the FHIR artifacts defined as part of this implementation guide.

### HL7 Hellas base profiles 

Base profiles for Greece

| | |
| :--- | :--- |
| [Patient profile: Greek base recommendations](StructureDefinition-patient-base.md) | Greek base recommendations for Patient profile.The patient record shall be compliant with EU and Greek base recommendations, and records/provides:* text, as a human interpretable/readable summary
* place of birth (via extension)
* identifier(s)
* name(s) and father's and mother's names (via extensions)
* telecom(s): contact information
* gender
* birthdate (and time, via extension)
* address(es)
* multiple births indicator, indicating which one in order was patient (indicating that patient has tween sibling(s)) and how many has been born (via extension)
****to be discussed:***** deceased status/flag
* patient's personal doctor
* patient's record managing organization
 |
| [Patient record example, with AMKA](Patient-With-Amka.md) | An example of Patient record with AMKA, Greek base recommendations |
| [Practitioner profile: Greek base recommendations](StructureDefinition-practitioner-base.md) | Greek base recommendations for Practitioner profile.The practitioner record shall be compliant with EU and Greek base recommendations, and records/provides:**TBD** |
| [Practitioner record example, with medical license](Practitioner-With-MedLic.md) | An example of practitioner record with medical license, Greek base recommendations |

### HL7 Hellas core profiles 

Core profiles for Greece

| | |
| :--- | :--- |
| [Patient profile: Greek core requirements](StructureDefinition-greek-patient.md) | Greek core requirements for Patient profile.The patient record shall be compliant with EU and Greek core requirements, and records/provides:**TBD** |
| [Patient record example](Patient-George-Papadopoulos.md) | An example of patient record, Greek core requirements |
| [Patient record example, missing name](Patient-No-Name-No-Address.md) | An example of patient record with missing name, Greek core requirements |
| [Patient record example, unstructured name](Patient-No-Structured-Name.md) | An example of patient record with unstructured name, Greek core requirements |
| [Practitioner profile: Greek core requirements](StructureDefinition-greek-practitioner.md) | Greek core requirements for Practitioner profile.The practitioner record shall be compliant with EU and Greek core requirements, and records/provides:**TBD** |
| [Practitioner record example](Practitioner-Ioannis-Papageorgiou.md) | An example of practitioner record, Greek base recommendations |

### HL7 Hellas logical models 

Logical models for Greece

| | |
| :--- | :--- |
| [Greek address logical model](StructureDefinition-GreekAddress.md) | FHIR logical model of Greek address derived from the[Logical models](./logical-models.md) |
| [Greek contact point logical model](StructureDefinition-GreekContact.md) | FHIR logical model of Greek contact point derived from the[Logical models](./logical-models.md) |
| [Greek identifier logical model](StructureDefinition-GreekIdentifier.md) | FHIR logical model of Greek identifier (patient, practitioner, but also device) derived from the[Logical models](./logical-models.md) |
| [Greek name logical model](StructureDefinition-GreekName.md) | FHIR logical model of Greek human name derived from the[Logical models](./logical-models.md) |
| [Greek patient record logical model](StructureDefinition-GreekPatient.md) | FHIR logical model of Greek patient record derived from the[Logical model](./logical-models.md#patient) |
| [Greek professional record logical model](StructureDefinition-GreekProfessional.md) | FHIR logical model of Greek professional record derived from the[Logical model](./logical-models.md#professional) |
| [Greek provider record logical model](StructureDefinition-GreekProvider.md) | FHIR logical model of Greek provider record derived from the[Logical model](./logical-models.md#provider) |
| [Greek service record logical model](StructureDefinition-GreekService.md) | FHIR logical model of Greek service record derived from the[Logical model](./logical-models.md#service) |

### Terminology: Value Sets 

These define sets of codes used by systems conforming to this implementation guide.

| | |
| :--- | :--- |
| [Practitioner specialty concepts' values](ValueSet-vs-practitioner-specialty.md) | Concepts' values defining practitioner's specialty |

### Terminology: Code Systems 

These define new code systems used by systems conforming to this implementation guide.

| | |
| :--- | :--- |
| [Practitioner specialty concepts](CodeSystem-cs-practitioner-specialty.md) | Concepts defining practitioner's specialty |

