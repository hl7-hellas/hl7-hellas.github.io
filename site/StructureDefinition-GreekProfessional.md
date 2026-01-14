# Greek professional record logical model - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Greek professional record logical model**

## Logical Model: Greek professional record logical model 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekProfessional | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:GreekProfessional |
| **Copyright/Legal**: HL7 Hellas | | |

 
FHIR logical model of Greek professional record derived from the[Logical model](./logical-models.md#professional) 

**Usages:**

* This Logical Model is not used by any profiles in this Implementation Guide

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/GreekProfessional)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-GreekProfessional.csv), [Excel](StructureDefinition-GreekProfessional.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "GreekProfessional",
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekProfessional",
  "version" : "0.0.1-draft",
  "name" : "GreekProfessional",
  "title" : "Greek professional record logical model",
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
  "description" : "FHIR logical model of Greek professional record derived from the [Logical model](./logical-models.html#professional)",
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
  "type" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekProfessional",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Base",
  "derivation" : "specialization",
  "differential" : {
    "element" : [
      {
        "id" : "GreekProfessional",
        "path" : "GreekProfessional",
        "short" : "Greek professional record logical model",
        "definition" : "FHIR logical model of Greek professional record derived from the [Logical model](./logical-models.html#professional)"
      },
      {
        "id" : "GreekProfessional.identifier",
        "path" : "GreekProfessional.identifier",
        "short" : "An identifier of the professional that is unique within assigning authority. Professional can have multiple identifiers",
        "definition" : "An identifier of the professional that is unique within assigning authority. Professional can have multiple identifiers",
        "min" : 1,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekIdentifier"
          }
        ]
      },
      {
        "id" : "GreekProfessional.name",
        "path" : "GreekProfessional.name",
        "short" : "Professional's name - Name may contain distinct parts and it should contain at least full name as an unstructured text",
        "definition" : "Professional's name - Name may contain distinct parts and it should contain at least full name as an unstructured text",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekName"
          }
        ]
      },
      {
        "id" : "GreekProfessional.gender",
        "path" : "GreekProfessional.gender",
        "short" : "Professional's gender for administration",
        "definition" : "Professional's gender for administration",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "FEMALE | MALE"
        }
      },
      {
        "id" : "GreekProfessional.addresses",
        "path" : "GreekProfessional.addresses",
        "short" : "Professional's address(es) for contact purposes. Addresses may contain distinct parts (e.g., street address with house number, postal code, and city), and it should contain at least full address as an unstructured text",
        "definition" : "Professional's address(es) for contact purposes. Addresses may contain distinct parts (e.g., street address with house number, postal code, and city), and it should contain at least full address as an unstructured text",
        "min" : 0,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekAddress"
          }
        ]
      },
      {
        "id" : "GreekProfessional.contacts",
        "path" : "GreekProfessional.contacts",
        "short" : "Professional's communication contact points such are phone number or an email address",
        "definition" : "Professional's communication contact points such are phone number or an email address",
        "min" : 0,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekContact"
          }
        ]
      },
      {
        "id" : "GreekProfessional.specialties",
        "path" : "GreekProfessional.specialties",
        "short" : "Information about the professional's specialties",
        "definition" : "Information about the professional's specialties",
        "min" : 1,
        "max" : "*",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "GENERAL/FAMILY MEDICINE | CARDIOLOGY | PEDIATRICS | RADIOLOGY"
        }
      }
    ]
  }
}

```
