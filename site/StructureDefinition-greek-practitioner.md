# Practitioner profile: Greek core requirements - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Practitioner profile: Greek core requirements**

## Resource Profile: Practitioner profile: Greek core requirements 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-practitioner | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:Greek_Practitioner |
| **Copyright/Legal**: HL7 Hellas | | |

 
Greek core requirements for Practitioner profile. 
The practitioner record shall be compliant with EU and Greek core requirements, and records/provides: 
**TBD** 

**Usages:**

* Examples for this Profile: [Practitioner/Ioannis-Papageorgiou](Practitioner-Ioannis-Papageorgiou.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/greek-practitioner)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-greek-practitioner.csv), [Excel](StructureDefinition-greek-practitioner.xlsx), [Schematron](StructureDefinition-greek-practitioner.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "greek-practitioner",
  "extension" : [
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-imposeProfile",
      "valueCanonical" : "http://hl7.eu/fhir/base-r5/StructureDefinition/practitioner-eu-core"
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-practitioner",
  "version" : "0.0.1-draft",
  "name" : "Greek_Practitioner",
  "title" : "Practitioner profile: Greek core requirements",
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
  "description" : "Greek core requirements for Practitioner profile.\n\nThe practitioner record shall be compliant with EU and Greek core requirements, and records/provides:\n\n_TBD_",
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
      "identity" : "v2",
      "uri" : "http://hl7.org/v2",
      "name" : "HL7 V2 Mapping"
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
      "identity" : "servd",
      "uri" : "http://www.omg.org/spec/ServD/1.0/",
      "name" : "ServD"
    }
  ],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Practitioner",
  "baseDefinition" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/practitioner-base",
  "derivation" : "constraint",
  "differential" : {
    "element" : [
      {
        "id" : "Practitioner",
        "path" : "Practitioner"
      },
      {
        "id" : "Practitioner.text",
        "path" : "Practitioner.text",
        "short" : "Human interpretable summary of the resource SHALL be provided"
      },
      {
        "id" : "Practitioner.identifier",
        "path" : "Practitioner.identifier",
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
        "short" : "Practitioner identifiers used in healthcare processes providing accurate practitioner and practitioner record identity. Practitioner identifiers SHALL contain at a Medical license number"
      },
      {
        "id" : "Practitioner.identifier:medlic",
        "path" : "Practitioner.identifier",
        "sliceName" : "medlic",
        "short" : "Medical license number is required identifier",
        "min" : 1,
        "max" : "1",
        "mustSupport" : true
      },
      {
        "id" : "Practitioner.identifier:medlic.use",
        "path" : "Practitioner.identifier.use",
        "short" : "Medical license number is official",
        "min" : 1,
        "patternCode" : "official",
        "mustSupport" : true
      },
      {
        "id" : "Practitioner.identifier:medlic.type",
        "path" : "Practitioner.identifier.type",
        "short" : "Medical license number is a national insurance number",
        "min" : 1,
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
              "code" : "MD",
              "display" : "Medical License number"
            }
          ]
        },
        "mustSupport" : true
      },
      {
        "id" : "Practitioner.identifier:medlic.system",
        "path" : "Practitioner.identifier.system",
        "short" : "Medical license number is issued by 2.16.840.1.113883.2.25.3.4.1.1.3",
        "patternUri" : "urn:oid:2.16.840.1.113883.2.25.3.4.1.1.3",
        "mustSupport" : true
      },
      {
        "id" : "Practitioner.identifier:medlic.value",
        "path" : "Practitioner.identifier.value",
        "short" : "The value of Medical license number",
        "mustSupport" : true
      },
      {
        "id" : "Practitioner.name",
        "path" : "Practitioner.name",
        "short" : "Name of a practitioner containing parts of the full name SHALL be provided. Surname and family name parts SHALL be recorded/provided without abbreviation or as initials",
        "constraint" : [
          {
            "key" : "gr-hcp-core-name",
            "severity" : "error",
            "human" : "given and family, or text, or a data-absent-reason extension SHALL be present",
            "expression" : "(family.exists() and given.exists()) or text.exists() or extension('http://hl7.org/fhir/StructureDefinition/data-absent-reason').exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-practitioner"
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Practitioner.name.extension:dataAbsentReason",
        "path" : "Practitioner.name.extension",
        "sliceName" : "dataAbsentReason",
        "short" : "Reason for missing practitioner's name. If practitioner's name is missing, the reason for missing SHALL be recorded/provided",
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
        "id" : "Practitioner.address",
        "path" : "Practitioner.address",
        "min" : 1,
        "constraint" : [
          {
            "key" : "gr-hcp-core-address",
            "severity" : "error",
            "human" : "line, city and postalCode, or a data-absent-reason extension SHALL be present",
            "expression" : "((line.exists() and city.exists() and postalCode.exists()) or text.exists()) or extension('http://hl7.org/fhir/StructureDefinition/data-absent-reason').exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-practitioner"
          }
        ],
        "mustSupport" : true
      },
      {
        "id" : "Practitioner.address.extension:dataAbsentReason",
        "path" : "Practitioner.address.extension",
        "sliceName" : "dataAbsentReason",
        "short" : "Reason for missing practitioner's address. If practitioner's address is missing, the reason for missing SHALL be recorded/provided",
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
        "id" : "Practitioner.qualification.code",
        "path" : "Practitioner.qualification.code",
        "binding" : {
          "strength" : "required",
          "description" : "Concepts defining practitioner's specialty",
          "valueSet" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/ValueSet/vs-practitioner-specialty"
        }
      }
    ]
  }
}

```
