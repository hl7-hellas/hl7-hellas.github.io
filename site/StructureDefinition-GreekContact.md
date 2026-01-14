# Greek contact point logical model - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Greek contact point logical model**

## Logical Model: Greek contact point logical model 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekContact | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:GreekContact |
| **Copyright/Legal**: HL7 Hellas | | |

 
FHIR logical model of Greek contact point derived from the[Logical models](./logical-models.md) 

**Usages:**

* Use this Logical Model: [Greek patient record logical model](StructureDefinition-GreekPatient.md), [Greek professional record logical model](StructureDefinition-GreekProfessional.md), [Greek provider record logical model](StructureDefinition-GreekProvider.md) and [Greek service record logical model](StructureDefinition-GreekService.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/GreekContact)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-GreekContact.csv), [Excel](StructureDefinition-GreekContact.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "GreekContact",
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekContact",
  "version" : "0.0.1-draft",
  "name" : "GreekContact",
  "title" : "Greek contact point logical model",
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
  "description" : "FHIR logical model of Greek contact point derived from the [Logical models](./logical-models.html)",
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
  "type" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekContact",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Base",
  "derivation" : "specialization",
  "differential" : {
    "element" : [
      {
        "id" : "GreekContact",
        "path" : "GreekContact",
        "short" : "Greek contact point logical model",
        "definition" : "FHIR logical model of Greek contact point derived from the [Logical models](./logical-models.html)"
      },
      {
        "id" : "GreekContact.value",
        "path" : "GreekContact.value",
        "short" : "The actual contact point details",
        "definition" : "The actual contact point details",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekContact.type",
        "path" : "GreekContact.type",
        "short" : "Information about contact point type",
        "definition" : "Information about contact point type",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "PHONE | EMAIL"
        }
      },
      {
        "id" : "GreekContact.use",
        "path" : "GreekContact.use",
        "short" : "Information about contact point use",
        "definition" : "Information about contact point use",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "HOME | WORK | OLD"
        }
      }
    ]
  }
}

```
