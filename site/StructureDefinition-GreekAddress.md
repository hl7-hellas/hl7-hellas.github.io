# Greek address logical model - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Greek address logical model**

## Logical Model: Greek address logical model 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekAddress | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:GreekAddress |
| **Copyright/Legal**: HL7 Hellas | | |

 
FHIR logical model of Greek address derived from the[Logical models](./logical-models.md) 

**Usages:**

* Use this Logical Model: [Greek patient record logical model](StructureDefinition-GreekPatient.md), [Greek professional record logical model](StructureDefinition-GreekProfessional.md), [Greek provider record logical model](StructureDefinition-GreekProvider.md) and [Greek service record logical model](StructureDefinition-GreekService.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/GreekAddress)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-GreekAddress.csv), [Excel](StructureDefinition-GreekAddress.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "GreekAddress",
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekAddress",
  "version" : "0.0.1-draft",
  "name" : "GreekAddress",
  "title" : "Greek address logical model",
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
  "description" : "FHIR logical model of Greek address derived from the [Logical models](./logical-models.html)",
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
  "type" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekAddress",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Base",
  "derivation" : "specialization",
  "differential" : {
    "element" : [
      {
        "id" : "GreekAddress",
        "path" : "GreekAddress",
        "short" : "Greek address logical model",
        "definition" : "FHIR logical model of Greek address derived from the [Logical models](./logical-models.html)"
      },
      {
        "id" : "GreekAddress.text",
        "path" : "GreekAddress.text",
        "short" : "The full address as it should be presented/displayed to human reader",
        "definition" : "The full address as it should be presented/displayed to human reader",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekAddress.use",
        "path" : "GreekAddress.use",
        "short" : "Information about the address' purpose",
        "definition" : "Information about the address' purpose",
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
      },
      {
        "id" : "GreekAddress.streetName",
        "path" : "GreekAddress.streetName",
        "short" : "Name of the street",
        "definition" : "Name of the street",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekAddress.houseNumber",
        "path" : "GreekAddress.houseNumber",
        "short" : "House number",
        "definition" : "House number",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekAddress.city",
        "path" : "GreekAddress.city",
        "short" : "City",
        "definition" : "City",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekAddress.postalCode",
        "path" : "GreekAddress.postalCode",
        "short" : "Postal code",
        "definition" : "Postal code",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "string"
          }
        ]
      },
      {
        "id" : "GreekAddress.country",
        "path" : "GreekAddress.country",
        "short" : "Country name (and country code)",
        "definition" : "Country name (and country code)",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "#GR \"Greece\" | #CY \"Cyprus\" | #MK \"North Macedonia\" | #AL \"Albania\""
        }
      }
    ]
  }
}

```
