# Greek service record logical model - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Greek service record logical model**

## Logical Model: Greek service record logical model 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekService | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:GreekService |
| **Copyright/Legal**: HL7 Hellas | | |

 
FHIR logical model of Greek service record derived from the[Logical model](./logical-models.md#service) 

**Usages:**

* This Logical Model is not used by any profiles in this Implementation Guide

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/GreekService)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-GreekService.csv), [Excel](StructureDefinition-GreekService.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "GreekService",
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekService",
  "version" : "0.0.1-draft",
  "name" : "GreekService",
  "title" : "Greek service record logical model",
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
  "description" : "FHIR logical model of Greek service record derived from the [Logical model](./logical-models.html#service)",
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
  "type" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekService",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Base",
  "derivation" : "specialization",
  "differential" : {
    "element" : [
      {
        "id" : "GreekService",
        "path" : "GreekService",
        "short" : "Greek service record logical model",
        "definition" : "FHIR logical model of Greek service record derived from the [Logical model](./logical-models.html#service)"
      },
      {
        "id" : "GreekService.identifier",
        "path" : "GreekService.identifier",
        "short" : "An identifier of the service that is unique within assigning authority",
        "definition" : "An identifier of the service that is unique within assigning authority",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekIdentifier"
          }
        ]
      },
      {
        "id" : "GreekService.name",
        "path" : "GreekService.name",
        "short" : "Service's name",
        "definition" : "Service's name",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekService.type",
        "path" : "GreekService.type",
        "short" : "Service's type",
        "definition" : "Service's type",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "MAGNETIC ANGIOGRAPHY | RADIOISOTOPIC CYSTOGRAM | BIOPSIES NEPHROSTOMIES | CT SCAN"
        }
      },
      {
        "id" : "GreekService.category",
        "path" : "GreekService.category",
        "short" : "High-level service's category",
        "definition" : "High-level service's category",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "DIAGNOSTIC PROCEDURES | IMAGING DIAGNOSTIC METHODS | SURGICAL PROCEDURES | NON-SURGICAL THERAPEUTIC PROCEDURES | OTHER PROCEDURES"
        }
      },
      {
        "id" : "GreekService.address",
        "path" : "GreekService.address",
        "short" : "Service's address for contact purposes",
        "definition" : "Service's address for contact purposes",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekAddress"
          }
        ]
      },
      {
        "id" : "GreekService.contacts",
        "path" : "GreekService.contacts",
        "short" : "Service's communication contact points such are phone number or an email address",
        "definition" : "Service's communication contact points such are phone number or an email address",
        "min" : 0,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekContact"
          }
        ]
      },
      {
        "id" : "GreekService.provider",
        "path" : "GreekService.provider",
        "short" : "Provider's parent organization",
        "definition" : "Provider's parent organization",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekProvider"
          }
        ]
      }
    ]
  }
}

```
