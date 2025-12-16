# Patient: Greek base recommendations - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Patient: Greek base recommendations**

## Resource Profile: Patient: Greek base recommendations 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/base-greek-patient | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:Base_Greek_Patient |
| **Copyright/Legal**: HL7 Hellas | | |

 
Greek base recommendations for Patient resource 

**Usages:**

* Derived from this Profile: [Patient: Greek core requirements](StructureDefinition-core-greek-patient.md)
* Examples for this Profile: [Patient/Base-Example-Patient](Patient-Base-Example-Patient.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/base-greek-patient)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-base-greek-patient.csv), [Excel](StructureDefinition-base-greek-patient.xlsx), [Schematron](StructureDefinition-base-greek-patient.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "base-greek-patient",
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
      "valueCanonical" : "http://hl7.eu/fhir/base-r5/StructureDefinition/patient-eu"
    }
  ],
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/base-greek-patient",
  "version" : "0.0.1-draft",
  "name" : "Base_Greek_Patient",
  "title" : "Patient: Greek base recommendations",
  "status" : "draft",
  "experimental" : false,
  "date" : "2025-12-12T14:09:17+02:00",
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
  "description" : "Greek base recommendations for Patient resource",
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
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Patient",
  "derivation" : "constraint",
  "differential" : {
    "element" : [
      {
        "id" : "Patient",
        "path" : "Patient"
      },
      {
        "id" : "Patient.extension",
        "path" : "Patient.extension",
        "slicing" : {
          "discriminator" : [
            {
              "type" : "value",
              "path" : "url"
            }
          ],
          "ordered" : false,
          "rules" : "open"
        }
      },
      {
        "id" : "Patient.extension:birthAddress",
        "path" : "Patient.extension",
        "sliceName" : "birthAddress",
        "short" : "The place of birth of the patient",
        "definition" : "Birth address is of Address datatype",
        "requirements" : "Patient's birth address should be recorded/provided and it should contain at least city and postal code if known. If the information is not available as structured elements, the 'text' element could be used.",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : ["http://hl7.org/fhir/StructureDefinition/patient-birthPlace"]
          }
        ]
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
        "short" : "Patient identifiers",
        "definition" : "Patient identifiers used in healthcare processes providing accurate patient and patient record identity",
        "requirements" : "Patient identifiers SHALL contain at least an AMKA identifier",
        "min" : 1,
        "mustSupport" : true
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
            "key" : "gr-amka-identifier",
            "severity" : "error",
            "human" : "AMKA is 11 digits identifier",
            "expression" : "value.matches('[0-9]{11}')",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/base-greek-patient"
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
        "short" : "AMKA is a social security number",
        "min" : 1,
        "patternCodeableConcept" : {
          "coding" : [
            {
              "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
              "code" : "SS",
              "display" : "Social Security number"
            }
          ]
        },
        "mustSupport" : true
      },
      {
        "id" : "Patient.identifier:amka.system",
        "path" : "Patient.identifier.system",
        "short" : "AMKA is issued by Υπουργείο Εργασίας και Κοινωνικής Ασφάλισης",
        "min" : 1,
        "patternUri" : "urn:oid:2.16.840.1.113883.2.25.3.4.1.1.2",
        "mustSupport" : true
      },
      {
        "id" : "Patient.identifier:amka.value",
        "path" : "Patient.identifier.value",
        "short" : "11 digits identifier",
        "min" : 1,
        "mustSupport" : true
      },
      {
        "id" : "Patient.name",
        "path" : "Patient.name",
        "short" : "Patient name(s)",
        "definition" : "Name of a patient containing parts of the full name",
        "requirements" : "Surname and family name parts should be recorded/provided without abbreviation or as initials"
      },
      {
        "id" : "Patient.name.extension:latinized",
        "path" : "Patient.name.extension",
        "sliceName" : "latinized",
        "short" : "Patient's name transliterated to latin script",
        "definition" : "Patient's name represented using standard alphabetic letters",
        "requirements" : "Patient's name should provide alphabetical form",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://hl7.org/fhir/StructureDefinition/iso21090-EN-representation"
            ]
          }
        ]
      },
      {
        "id" : "Patient.name.extension:latinized.value[x]",
        "path" : "Patient.name.extension.value[x]",
        "patternCode" : "ABC"
      },
      {
        "id" : "Patient.name.family.extension",
        "path" : "Patient.name.family.extension",
        "slicing" : {
          "discriminator" : [
            {
              "type" : "value",
              "path" : "url"
            }
          ],
          "ordered" : false,
          "rules" : "open"
        }
      },
      {
        "id" : "Patient.name.family.extension:fatherName",
        "path" : "Patient.name.family.extension",
        "sliceName" : "fatherName",
        "short" : "Patient's father name",
        "definition" : "Patient's name in Greece usually contains fathers name",
        "requirements" : "Patient's father name should be recorded/provided if known",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://hl7.org/fhir/StructureDefinition/humanname-fathers-family"
            ]
          }
        ]
      },
      {
        "id" : "Patient.name.family.extension:motherName",
        "path" : "Patient.name.family.extension",
        "sliceName" : "motherName",
        "short" : "Patient's mother name",
        "definition" : "Patient's name may contain mother name",
        "requirements" : "Patient's mother name should be recorded/provided if known",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://hl7.org/fhir/StructureDefinition/humanname-mothers-family"
            ]
          }
        ]
      },
      {
        "id" : "Patient.gender",
        "path" : "Patient.gender",
        "short" : "Patient gender",
        "definition" : "Patient gender for administration and record keeping purposes: https://hl7.org/fhir/patient.html#gender",
        "requirements" : "Patient's gender should be recorded/provided"
      },
      {
        "id" : "Patient.birthDate.extension",
        "path" : "Patient.birthDate.extension",
        "slicing" : {
          "discriminator" : [
            {
              "type" : "value",
              "path" : "url"
            }
          ],
          "ordered" : false,
          "rules" : "open"
        }
      },
      {
        "id" : "Patient.birthDate.extension:birthTime",
        "path" : "Patient.birthDate.extension",
        "sliceName" : "birthTime",
        "short" : "Patient's birth time information should be populated if known",
        "definition" : "Patient's birth time (required in Neonatology) to complement birthDate providing precision",
        "requirements" : "Patient's birth time information should be recorded/provided if known",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : ["http://hl7.org/fhir/StructureDefinition/patient-birthTime"]
          }
        ]
      },
      {
        "id" : "Patient.address",
        "path" : "Patient.address",
        "short" : "TBD"
      },
      {
        "id" : "Patient.maritalStatus",
        "path" : "Patient.maritalStatus",
        "short" : "TBD"
      },
      {
        "id" : "Patient.multipleBirth[x]",
        "path" : "Patient.multipleBirth[x]",
        "short" : "Patient was born with siblings",
        "definition" : "If patient was part of a multiple birth this information should be recorded/provided",
        "requirements" : "The value used should be boolean for negative or an integer for positive, representing order of birth: 1 for the 1st born, 2 for the 2nd born, etc."
      },
      {
        "id" : "Patient.multipleBirth[x].extension:multiBirthTotal",
        "path" : "Patient.multipleBirth[x].extension",
        "sliceName" : "multiBirthTotal",
        "short" : "Number of patient's siblings at multiple birth time",
        "definition" : "In case of multipleBirth this should be populated if known",
        "requirements" : "If multipleBirth records/provides an integer, this should be populated",
        "min" : 0,
        "max" : "1",
        "type" : [
          {
            "code" : "Extension",
            "profile" : [
              "http://hl7.org/fhir/StructureDefinition/patient-multipleBirthTotal"
            ]
          }
        ]
      },
      {
        "id" : "Patient.contact",
        "path" : "Patient.contact",
        "short" : "TBD"
      },
      {
        "id" : "Patient.communication.language",
        "path" : "Patient.communication.language",
        "short" : "Language used (spoken/understood) by patient",
        "definition" : "Language appropriate for communication with patient because the patient is using it.",
        "requirements" : "Patient communication language should be recorded/provided if it is not Greek language"
      },
      {
        "id" : "Patient.generalPractitioner",
        "path" : "Patient.generalPractitioner",
        "short" : "TBD"
      },
      {
        "id" : "Patient.managingOrganization",
        "path" : "Patient.managingOrganization",
        "short" : "TBD"
      }
    ]
  }
}

```
