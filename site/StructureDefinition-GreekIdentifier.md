# Greek identifier logical model - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Greek identifier logical model**

## Logical Model: Greek identifier logical model 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekIdentifier | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:GreekIdentifier |
| **Copyright/Legal**: HL7 Hellas | | |

 
FHIR logical model of Greek identifier (patient, practitioner, but also device) derived from the[Logical models](./logical-models.md) 

**Usages:**

* Use this Logical Model: [Greek patient record logical model](StructureDefinition-GreekPatient.md), [Greek professional record logical model](StructureDefinition-GreekProfessional.md), [Greek provider record logical model](StructureDefinition-GreekProvider.md) and [Greek service record logical model](StructureDefinition-GreekService.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/GreekIdentifier)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-GreekIdentifier.csv), [Excel](StructureDefinition-GreekIdentifier.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "GreekIdentifier",
  "extension" : [
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
      "valueInteger" : 0,
      "_valueInteger" : {
        "extension" : [
          {
            "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-conformance-derivedFrom",
            "valueCanonical" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/ImplementationGuide/hl7.fhir.gr.base-and-core-r5"
          }
        ]
      }
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
      "valueCode" : "draft",
      "_valueCode" : {
        "extension" : [
          {
            "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-conformance-derivedFrom",
            "valueCanonical" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/ImplementationGuide/hl7.fhir.gr.base-and-core-r5"
          }
        ]
      }
    }
  ],
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekIdentifier",
  "version" : "0.0.1-draft",
  "name" : "GreekIdentifier",
  "title" : "Greek identifier logical model",
  "status" : "draft",
  "date" : "2026-01-14T09:59:01+02:00",
  "publisher" : "HL7 Hellas",
  "contact" : [
    {
      "name" : "HL7 Hellas",
      "telecom" : [
        {
          "system" : "url",
          "value" : "https://hl7-hellas.gr/"
        }
      ]
    },
    {
      "name" : "HL7 Hellas",
      "telecom" : [
        {
          "system" : "url",
          "value" : "https://hl7-hellas.gr/"
        }
      ]
    }
  ],
  "description" : "FHIR logical model of Greek identifier (patient, practitioner, but also device) derived from the [Logical models](./logical-models.html)",
  "jurisdiction" : [
    {
      "coding" : [
        {
          "system" : "urn:iso:std:iso:3166",
          "code" : "GR"
        }
      ]
    }
  ],
  "copyright" : "HL7 Hellas",
  "fhirVersion" : "5.0.0",
  "mapping" : [
    {
      "identity" : "rim",
      "uri" : "http://hl7.org/v3",
      "name" : "RIM Mapping"
    }
  ],
  "kind" : "logical",
  "abstract" : false,
  "type" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekIdentifier",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Base",
  "derivation" : "specialization",
  "differential" : {
    "element" : [
      {
        "id" : "GreekIdentifier",
        "path" : "GreekIdentifier",
        "short" : "Greek identifier logical model",
        "definition" : "FHIR logical model of Greek identifier (patient, practitioner, but also device) derived from the [Logical models](./logical-models.html)"
      },
      {
        "id" : "GreekIdentifier.value",
        "path" : "GreekIdentifier.value",
        "short" : "The unique value of this identifier",
        "definition" : "The unique value of this identifier",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekIdentifier.issuer",
        "path" : "GreekIdentifier.issuer",
        "short" : "Issuer of this identifier",
        "definition" : "Issuer of this identifier",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekIdentifier.type",
        "path" : "GreekIdentifier.type",
        "short" : "The type of this identifier to be used to determine a purpose of use of this identifier",
        "definition" : "The type of this identifier to be used to determine a purpose of use of this identifier",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "PASSPORT NUMBER | MEDICAL RECORD NUMBER | TAX ID | NATIONAL INSURANCE ID | SOCIAL BENEFICIARY ID | EMPLOYER NUMBER | PROVIDER NUMBER | MEDICAL LICENSE NUMBER | FILLER ID | DEVICE ID | SERIAL NUMBER"
        }
      }
    ]
  }
}

```
