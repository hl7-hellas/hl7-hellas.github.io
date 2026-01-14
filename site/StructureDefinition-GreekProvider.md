# Greek provider record logical model - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Greek provider record logical model**

## Logical Model: Greek provider record logical model 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekProvider | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:GreekProvider |
| **Copyright/Legal**: HL7 Hellas | | |

 
FHIR logical model of Greek provider record derived from the[Logical model](./logical-models.md#provider) 

**Usages:**

* Use this Logical Model: [Greek provider record logical model](StructureDefinition-GreekProvider.md) and [Greek service record logical model](StructureDefinition-GreekService.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/GreekProvider)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-GreekProvider.csv), [Excel](StructureDefinition-GreekProvider.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "GreekProvider",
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekProvider",
  "version" : "0.0.1-draft",
  "name" : "GreekProvider",
  "title" : "Greek provider record logical model",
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
  "description" : "FHIR logical model of Greek provider record derived from the [Logical model](./logical-models.html#provider)",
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
  "type" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekProvider",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Base",
  "derivation" : "specialization",
  "differential" : {
    "element" : [
      {
        "id" : "GreekProvider",
        "path" : "GreekProvider",
        "short" : "Greek provider record logical model",
        "definition" : "FHIR logical model of Greek provider record derived from the [Logical model](./logical-models.html#provider)"
      },
      {
        "id" : "GreekProvider.identifier",
        "path" : "GreekProvider.identifier",
        "short" : "An identifier of the provider that is unique within assigning authority",
        "definition" : "An identifier of the provider that is unique within assigning authority",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekIdentifier"
          }
        ]
      },
      {
        "id" : "GreekProvider.name",
        "path" : "GreekProvider.name",
        "short" : "Provider's name",
        "definition" : "Provider's name",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekProvider.type",
        "path" : "GreekProvider.type",
        "short" : "Provider's type",
        "definition" : "Provider's type",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "PRIMARY HEALTH CARE UNIT | MUNICIPAL CLINIC | REGIONAL CLINIC | DAY CARE UNIT | HOSPITAL"
        }
      },
      {
        "id" : "GreekProvider.address",
        "path" : "GreekProvider.address",
        "short" : "Provider's address for administrative and contact purposes",
        "definition" : "Provider's address for administrative and contact purposes",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekAddress"
          }
        ]
      },
      {
        "id" : "GreekProvider.contacts",
        "path" : "GreekProvider.contacts",
        "short" : "Provider's communication contact points such are phone number or an email address",
        "definition" : "Provider's communication contact points such are phone number or an email address",
        "min" : 0,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekContact"
          }
        ]
      },
      {
        "id" : "GreekProvider.parent",
        "path" : "GreekProvider.parent",
        "short" : "Provider's parent organization",
        "definition" : "Provider's parent organization",
        "min" : 0,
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
