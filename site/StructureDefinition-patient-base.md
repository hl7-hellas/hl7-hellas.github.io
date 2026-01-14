# Patient profile: Greek base recommendations - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Patient profile: Greek base recommendations**

## Resource Profile: Patient profile: Greek base recommendations 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/patient-base | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:Patient_Base |
| **Copyright/Legal**: HL7 Hellas | | |

 
Greek base recommendations for Patient profile. 
The patient record shall be compliant with EU and Greek base recommendations, and records/provides: 
* text, as a human interpretable/readable summary
* place of birth (via extension)
* identifier(s)
* name(s) and father's and mother's names (via extensions)
* telecom(s): contact information
* gender
* birthdate (and time, via extension)
* address(es)
* multiple births indicator, indicating which one in order was patient (indicating that patient has tween sibling(s)) and how many has been born (via extension)
 
****to be discussed:**** 
* deceased status/flag
* patient's personal doctor
* patient's record managing organization
 

**Usages:**

* Derived from this Profile: [Patient profile: Greek core requirements](StructureDefinition-greek-patient.md)
* Examples for this Profile: [Patient/With-Amka](Patient-With-Amka.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/hl7.fhir.gr.base-and-core-r5|current/StructureDefinition/patient-base)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-patient-base.csv), [Excel](StructureDefinition-patient-base.xlsx), [Schematron](StructureDefinition-patient-base.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "patient-base",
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
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/patient-base",
  "version" : "0.0.1-draft",
  "name" : "Patient_Base",
  "title" : "Patient profile: Greek base recommendations",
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
  "description" : "Greek base recommendations for Patient profile.\n\nThe patient record shall be compliant with EU and Greek base recommendations, and records/provides:\n\n- text, as a human interpretable/readable summary\n- place of birth (via extension)\n- identifier(s)\n- name(s) and father's and mother's names (via extensions)\n- telecom(s): contact information\n- gender\n- birthdate (and time, via extension)\n- address(es)\n- multiple births indicator, indicating which one in order was patient (indicating that patient has tween sibling(s)) and how many has been born (via extension)\n\n___to be discussed:___\n\n- deceased status/flag\n- patient's personal doctor\n- patient's record managing organization",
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
        "id" : "Patient.text",
        "path" : "Patient.text",
        "short" : "Human interpretable summary of the resource SHOULD be provided"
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
        "id" : "Patient.extension:birthPlace",
        "path" : "Patient.extension",
        "sliceName" : "birthPlace",
        "short" : "The place of birth of the patient SHOULD be recorded/provided and it SHOULD contain at least city and postal code if known. If the information is not available as structured elements, the 'text' element could be used.",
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
        "id" : "Patient.extension:birthPlace.value[x].city",
        "path" : "Patient.extension.value[x].city",
        "short" : "The city of birth of the patient SHOULD be recorded/provided",
        "min" : 1
      },
      {
        "id" : "Patient.extension:birthPlace.value[x].postalCode",
        "path" : "Patient.extension.value[x].postalCode",
        "short" : "The postal code of birth of the patient SHOULD be recorded/provided",
        "min" : 1
      },
      {
        "id" : "Patient.identifier",
        "path" : "Patient.identifier",
        "short" : "Patient identifiers used in healthcare processes providing accurate patient and patient record identity. Patient identifiers SHOULD contain at least one and it SHOULD be an AMKA identifier",
        "min" : 1
      },
      {
        "id" : "Patient.identifier.system",
        "path" : "Patient.identifier.system",
        "short" : "The issue of an identifier SHALL be provided, otherwise the identifier can't be unique across settings",
        "min" : 1
      },
      {
        "id" : "Patient.identifier.value",
        "path" : "Patient.identifier.value",
        "short" : "The actual value of an identifier SHALL be provided",
        "min" : 1
      },
      {
        "id" : "Patient.name",
        "path" : "Patient.name",
        "short" : "Name of a patient containing parts of the full name SHALL be provided. Surname and family name parts SHOULD be recorded/provided without abbreviation or as initials",
        "min" : 1,
        "constraint" : [
          {
            "key" : "gr-pat-base-name",
            "severity" : "warning",
            "human" : "given and family, or text SHOULD be present",
            "expression" : "(family.exists() and given.exists()) or text.exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/patient-base"
          }
        ]
      },
      {
        "id" : "Patient.name.text",
        "path" : "Patient.name.text",
        "short" : "Patient's full name containing father's name SHOULD be recorded/provided. The full name as it SHOULD be presented/displayed to human reader."
      },
      {
        "id" : "Patient.name.family",
        "path" : "Patient.name.family",
        "short" : "Patient's family name without abbreviation or as initials"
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
        "short" : "Patient's name in Greece SHOULD record/provide father's name if known",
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
        "short" : "Patient's mother name SHOULD be recorded/provided if known",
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
        "id" : "Patient.name.given",
        "path" : "Patient.name.given",
        "short" : "Patient's given (first) name without abbreviation or as initials"
      },
      {
        "id" : "Patient.telecom.value",
        "path" : "Patient.telecom.value",
        "short" : "The actual value of contact information SHOULD be provided",
        "min" : 1
      },
      {
        "id" : "Patient.gender",
        "path" : "Patient.gender",
        "short" : "Patient gender for administration and record keeping purposes SHALL be recorded/provided",
        "min" : 1
      },
      {
        "id" : "Patient.birthDate",
        "path" : "Patient.birthDate",
        "short" : "Patient's date of birth SHALL be recorded/provided",
        "min" : 1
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
        "short" : "Patient's birth time, (required in Neonatology) to complement birthDate providing precision, SHOULD be recorded/provided if known",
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
        "short" : "Address of a patient SHALL provide either street name and house number, city, and postal code parts, or text be presented/displayed to human reader",
        "constraint" : [
          {
            "key" : "gr-pat-base-address",
            "severity" : "warning",
            "human" : "line, city and postalCode, or text SHOULD be present",
            "expression" : "(line.exists() and city.exists() and postalCode.exists()) or text.exists()",
            "source" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/patient-base"
          }
        ]
      },
      {
        "id" : "Patient.multipleBirth[x]",
        "path" : "Patient.multipleBirth[x]",
        "short" : "If patient was born with siblings, the value SHOULD be recorded"
      },
      {
        "id" : "Patient.multipleBirth[x].extension:multiBirthTotal",
        "path" : "Patient.multipleBirth[x].extension",
        "sliceName" : "multiBirthTotal",
        "short" : "Number of patient's siblings born at the same birth time",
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
      }
    ]
  }
}

```
