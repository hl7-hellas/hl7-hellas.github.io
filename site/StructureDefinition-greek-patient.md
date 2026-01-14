# Patient profile: Greek core requirements - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Patient profile: Greek core requirements**

## Resource Profile: Patient profile: Greek core requirements 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-patient | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:Greek_Patient |
| **Copyright/Legal**: HL7 Hellas | | |

 
Greek core requirements for Patient profile. 
The patient record shall be compliant with EU and Greek core requirements, and records/provides: 
**TBD** 

**Usages:**

* Examples for this Profile: [Patient/George-Papadopoulos](Patient-George-Papadopoulos.md), [Patient/No-Name-No-Address](Patient-No-Name-No-Address.md) and [Patient/No-Structured-Name](Patient-No-Structured-Name.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/greek-patient)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-greek-patient.csv), [Excel](StructureDefinition-greek-patient.xlsx), [Schematron](StructureDefinition-greek-patient.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "greek-patient",
  "extension" : [
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-imposeProfile",
      "valueCanonical" : "http://hl7.eu/fhir/base-r5/StructureDefinition/patient-eu-core"
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
      "valueInteger" : 0
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
      "valueCode" : "draft"
    }
  ],
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-patient",
  "version" : "0.0.1-draft",
  "name" : "Greek_Patient",
  "title" : "Patient profile: Greek core requirements",
  "status" : "draft",
  "experimental" : false,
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
  "description" : "Greek core requirements for Patient profile.\n\nThe patient record shall be compliant with EU and Greek core requirements, and records/provides:\n\n_TBD_",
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
      "identity" : "w5",
      "uri" : "http://hl7.org/fhir/fivews",
      "name" : "FiveWs Pattern Mapping"
    },
    {
      "identity" : "rim",
      "uri" : "http://hl7.org/v3",
      "name" : "RIM Mapping"
    },
    {
      "identity" : "interface",
      "uri" : "http://hl7.org/fhir/interface",
      "name" : "Interface Pattern"
    },
    {
      "identity" : "cda",
      "uri" : "http://hl7.org/v3/cda",
      "name" : "CDA (R2)"
    },
    {
      "identity" : "v2",
      "uri" : "http://hl7.org/v2",
      "name" : "HL7 V2 Mapping"
    },
    {
      "identity" : "loinc",
      "uri" : "http://loinc.org",
      "name" : "LOINC code for the element"
    }
  ],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Patient",
  "baseDefinition" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/patient-base",
  "derivation" : "constraint",
  "differential" : {
    "element" : [
      {
        "id" : "Patient",
        "path" : "Patient"
      },
      {
        "id" : "Patient.text",
        "path" : "Patient.text",
        "short" : "Human interpretable summary of the resource SHALL be provided",
        "min" : 1,
        "mustSupport" : true
      },
      {
        "id" : "Patient.identifier",
        "path" : "Patient.identifier",
        "slicing" : {
          "discriminator" : [
            {
              "type" : "value",
              "path" : "type"
            },
            {
              "type" : "value",
              "path" : "system"
            }
          ],
          "rules" : "open"
        },
        "short" : "Patient identifiers used in healthcare processes providing accurate patient and patient record identity. Patient identifiers SHALL contain at least an AMKA identifier"
      },
      {
        "id" : "Patient.identifier:amka",
        "path" : "Patient.identifier",
        "sliceName" : "amka",
        "short" : "AMKA is required identifier",
        "min" : 1,
        "max" : "1",
        "constraint" : [
          {
            "key" : "gr-pat-core-id-amka",
            "severity" : "error",
            "human" : "AMKA is 11 digits identifier",
            "expression" : "value.matches('[0-9]{11}')",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-patient"
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Patient.identifier:amka.use",
        "path" : "Patient.identifier.use",
        "short" : "AMKA is an official identity",
        "min" : 1,
        "patternCode" : "official",
        "mustSupport" : true
      },
      {
        "id" : "Patient.identifier:amka.type",
        "path" : "Patient.identifier.type",
        "short" : "AMKA is a national insurance number",
        "min" : 1,
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
              "code" : "NIIP",
              "display" : "National Insurance Payor Identifier (Payor)"
            }
          ]
        },
        "mustSupport" : true
      },
      {
        "id" : "Patient.identifier:amka.system",
        "path" : "Patient.identifier.system",
        "short" : "AMKA is issued by Υπουργείο Εργασίας και Κοινωνικής Ασφάλισης",
        "patternUri" : "urn:oid:2.16.840.1.113883.2.25.3.4.1.1.2",
        "mustSupport" : true
      },
      {
        "id" : "Patient.identifier:amka.value",
        "path" : "Patient.identifier.value",
        "short" : "11 digits identifier",
        "mustSupport" : true
      },
      {
        "id" : "Patient.name",
        "path" : "Patient.name",
        "short" : "Name of a patient containing parts of the full name. Given (first) name and family name (surname) parts SHALL be recorded/provided without abbreviation or as initials",
        "constraint" : [
          {
            "key" : "gr-pat-core-name",
            "severity" : "error",
            "human" : "given and family, or text, or a data-absent-reason extension SHALL be present",
            "expression" : "(family.exists() and given.exists()) or text.exists() or extension('http://hl7.org/fhir/StructureDefinition/data-absent-reason').exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-patient"
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Patient.name.extension:dataAbsentReason",
        "path" : "Patient.name.extension",
        "sliceName" : "dataAbsentReason",
        "short" : "Reason for missing patient's name. If patient's name is missing, the reason for missing SHALL be recorded/provided",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : ["http://hl7.org/fhir/StructureDefinition/data-absent-reason"]
          }
        ]
      },
      {
        "id" : "Patient.address",
        "path" : "Patient.address",
        "min" : 1,
        "constraint" : [
          {
            "key" : "gr-pat-core-address",
            "severity" : "error",
            "human" : "line, city and postalCode, or a data-absent-reason extension SHALL be present",
            "expression" : "((line.exists() and city.exists() and postalCode.exists()) or text.exists()) or extension('http://hl7.org/fhir/StructureDefinition/data-absent-reason').exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-patient"
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Patient.address.extension:dataAbsentReason",
        "path" : "Patient.address.extension",
        "sliceName" : "dataAbsentReason",
        "short" : "Reason for missing patient's address. If patient's address is missing, the reason for missing SHALL be recorded/provided",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : ["http://hl7.org/fhir/StructureDefinition/data-absent-reason"]
          }
        ]
      }
    ]
  }
}

```
