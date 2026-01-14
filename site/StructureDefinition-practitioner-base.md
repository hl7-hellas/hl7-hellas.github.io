# Practitioner profile: Greek base recommendations - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Practitioner profile: Greek base recommendations**

## Resource Profile: Practitioner profile: Greek base recommendations 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/practitioner-base | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:Practitioner_Base |
| **Copyright/Legal**: HL7 Hellas | | |

 
Greek base recommendations for Practitioner profile. 
The practitioner record shall be compliant with EU and Greek base recommendations, and records/provides: 
**TBD** 

**Usages:**

* Derived from this Profile: [Practitioner profile: Greek core requirements](StructureDefinition-greek-practitioner.md)
* Examples for this Profile: [Practitioner/With-MedLic](Practitioner-With-MedLic.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/practitioner-base)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-practitioner-base.csv), [Excel](StructureDefinition-practitioner-base.xlsx), [Schematron](StructureDefinition-practitioner-base.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "practitioner-base",
  "extension" : [
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
      "valueInteger" : 0
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
      "valueCode" : "draft"
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-imposeProfile",
      "valueCanonical" : "http://hl7.eu/fhir/base-r5/StructureDefinition/practitioner-eu"
    }
  ],
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/practitioner-base",
  "version" : "0.0.1-draft",
  "name" : "Practitioner_Base",
  "title" : "Practitioner profile: Greek base recommendations",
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
  "description" : "Greek base recommendations for Practitioner profile.\n\nThe practitioner record shall be compliant with EU and Greek base recommendations, and records/provides:\n\n_TBD_",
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
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Practitioner",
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
        "short" : "Human interpretable summary of the resource SHOULD be provided"
      },
      {
        "id" : "Practitioner.identifier",
        "path" : "Practitioner.identifier",
        "short" : "Practitioner identifiers used in healthcare processes providing accurate practitioner and practitioner record identity. Practitioner identifiers SHOULD contain at least one identifier",
        "min" : 1
      },
      {
        "id" : "Practitioner.identifier.system",
        "path" : "Practitioner.identifier.system",
        "short" : "The issue of an identifier SHALL be provided, otherwise the identifier can't be unique across settings",
        "min" : 1
      },
      {
        "id" : "Practitioner.identifier.value",
        "path" : "Practitioner.identifier.value",
        "short" : "The actual value of an identifier SHALL be provided",
        "min" : 1
      },
      {
        "id" : "Practitioner.name",
        "path" : "Practitioner.name",
        "short" : "Name of a practitioner containing parts of the full name SHALL be provided. Surname and family name parts SHOULD be recorded/provided without abbreviation or as initials",
        "min" : 1,
        "constraint" : [
          {
            "key" : "gr-hcp-base-name",
            "severity" : "warning",
            "human" : "given and family, or text SHOULD be present",
            "expression" : "(family.exists() and given.exists()) or text.exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/practitioner-base"
          }
        ]
      },
      {
        "id" : "Practitioner.name.text",
        "path" : "Practitioner.name.text",
        "short" : "Practitioner's full name containing father's name SHOULD be recorded/provided. The full name as it SHOULD be presented/displayed to human reader."
      },
      {
        "id" : "Practitioner.name.family",
        "path" : "Practitioner.name.family",
        "short" : "Practitioner's family name without abbreviation or as initials"
      },
      {
        "id" : "Practitioner.name.given",
        "path" : "Practitioner.name.given",
        "short" : "Practitioner's given (first) name without abbreviation or as initials"
      },
      {
        "id" : "Practitioner.telecom.value",
        "path" : "Practitioner.telecom.value",
        "short" : "The actual value of contact information SHOULD be provided",
        "min" : 1
      },
      {
        "id" : "Practitioner.gender",
        "path" : "Practitioner.gender",
        "short" : "Practitioner gender for administration and record keeping purposes SHALL be recorded/provided"
      },
      {
        "id" : "Practitioner.address",
        "path" : "Practitioner.address",
        "short" : "Address of a practitioner SHALL provide either street name and house number, city, and postal code parts, or text be presented/displayed to human reader",
        "constraint" : [
          {
            "key" : "gr-hcp-base-address",
            "severity" : "warning",
            "human" : "line, city and postalCode, or text SHOULD be present",
            "expression" : "(line.exists() and city.exists() and postalCode.exists()) or text.exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/practitioner-base"
          }
        ]
      },
      {
        "id" : "Practitioner.qualification",
        "path" : "Practitioner.qualification",
        "short" : "Practitioner record SHOULD contain at least one specialty",
        "min" : 1
      },
      {
        "id" : "Practitioner.qualification.code",
        "path" : "Practitioner.qualification.code",
        "binding" : {
          "strength" : "preferred",
          "description" : "Example concepts defining practitioner's specialty",
          "valueSet" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/ValueSet/vs-practitioner-specialty"
        }
      }
    ]
  }
}

```
