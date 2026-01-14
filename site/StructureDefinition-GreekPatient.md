# Greek patient record logical model - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Greek patient record logical model**

## Logical Model: Greek patient record logical model 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekPatient | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:GreekPatient |
| **Copyright/Legal**: HL7 Hellas | | |

 
FHIR logical model of Greek patient record derived from the[Logical model](./logical-models.md#patient) 

**Usages:**

* This Logical Model is not used by any profiles in this Implementation Guide

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/GreekPatient)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-GreekPatient.csv), [Excel](StructureDefinition-GreekPatient.xlsx) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "GreekPatient",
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekPatient",
  "version" : "0.0.1-draft",
  "name" : "GreekPatient",
  "title" : "Greek patient record logical model",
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
  "description" : "FHIR logical model of Greek patient record derived from the [Logical model](./logical-models.html#patient)",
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
  "type" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekPatient",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Base",
  "derivation" : "specialization",
  "differential" : {
    "element" : [
      {
        "id" : "GreekPatient",
        "path" : "GreekPatient",
        "short" : "Greek patient record logical model",
        "definition" : "FHIR logical model of Greek patient record derived from the [Logical model](./logical-models.html#patient)"
      },
      {
        "id" : "GreekPatient.identifier",
        "path" : "GreekPatient.identifier",
        "short" : "An identifier of the patient that is unique within assigning authority. At least an ΑΜΚΑ (Αριθμός Μητρώου Κοινωνικής Ασφάλισης) for the Greek employment and insurance identification. Patient can have other identifiers",
        "definition" : "An identifier of the patient that is unique within assigning authority. At least an ΑΜΚΑ (Αριθμός Μητρώου Κοινωνικής Ασφάλισης) for the Greek employment and insurance identification. Patient can have other identifiers",
        "min" : 1,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekIdentifier"
          }
        ]
      },
      {
        "id" : "GreekPatient.name",
        "path" : "GreekPatient.name",
        "short" : "Patient's name(s) - Name may contain distinct parts and it should contain at least full name as an unstructured text",
        "definition" : "Patient's name(s) - Name may contain distinct parts and it should contain at least full name as an unstructured text",
        "min" : 1,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekName"
          }
        ]
      },
      {
        "id" : "GreekPatient.dateOfBirth",
        "path" : "GreekPatient.dateOfBirth",
        "short" : "The date of birth of the patient",
        "definition" : "The date of birth of the patient",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "dateTime"
          }
        ]
      },
      {
        "id" : "GreekPatient.gender",
        "path" : "GreekPatient.gender",
        "short" : "Patient's gender for administration and record keeping purposes",
        "definition" : "Patient's gender for administration and record keeping purposes",
        "min" : 1,
        "max" : "1",
        "type" : [
          {
            "code" : "code"
          }
        ],
        "binding" : {
          "strength" : "example",
          "description" : "FEMALE | MALE | UNKNOWN"
        }
      },
      {
        "id" : "GreekPatient.addresses",
        "path" : "GreekPatient.addresses",
        "short" : "Patient's address(es) for administrative and contact purposes. Addresses may contain distinct parts (e.g., street address with house number, postal code, and city), and it should contain at least full address as an unstructured text",
        "definition" : "Patient's address(es) for administrative and contact purposes. Addresses may contain distinct parts (e.g., street address with house number, postal code, and city), and it should contain at least full address as an unstructured text",
        "min" : 0,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekAddress"
          }
        ]
      },
      {
        "id" : "GreekPatient.contacts",
        "path" : "GreekPatient.contacts",
        "short" : "Patient's communication contact points such are phone number or an email address",
        "definition" : "Patient's communication contact points such are phone number or an email address",
        "min" : 0,
        "max" : "*",
        "type" : [
          {
            "code" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/GreekContact"
          }
        ]
      }
    ]
  }
}

```
