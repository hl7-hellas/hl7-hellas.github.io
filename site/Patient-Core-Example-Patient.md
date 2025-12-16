# Patient example: Greek core - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Patient example: Greek core**

## Example Patient: Patient example: Greek core

| |
| :--- |
| *Page standards status:*[Informative](http://hl7.org/fhir/R5/versions.html#std-process) |

Profiles: [Patient: Greek core requirements](StructureDefinition-core-greek-patient.md), [Patient (EU core)](http://hl7.eu/fhir/base-r5/0.1.0/StructureDefinition-patient-eu-core.html)

Γεώργιος Παπαδόπουλος Male, DoB: 1961-02-28 ( Social Security number: 01018022432 (use: official, ))

-------

| | |
| :--- | :--- |
| Multiple Birth: | 1 |
| Alt. Name: | Geórgios Papadópoulos |
| Language: | Greek (Greece) |
| [Patient Birth Place](http://hl7.org/fhir/extensions/5.2.0/StructureDefinition-patient-birthPlace.html) | Αθήνα 105 51 |



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "Core-Example-Patient",
  "meta" : {
    "profile" : [
      "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/core-greek-patient",
      "http://hl7.eu/fhir/base-r5/StructureDefinition/patient-eu-core"
    ]
  },
  "extension" : [
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/patient-birthPlace",
      "valueAddress" : {
        "city" : "Αθήνα",
        "postalCode" : "105 51"
      }
    }
  ],
  "identifier" : [
    {
      "use" : "official",
      "type" : {
        "coding" : [
          {
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "SS",
            "display" : "Social Security number"
          }
        ]
      },
      "system" : "urn:oid:2.16.840.1.113883.2.25.3.4.1.1.2",
      "value" : "01018022432"
    }
  ],
  "name" : [
    {
      "extension" : [
        {
          "url" : "http://hl7.org/fhir/StructureDefinition/iso21090-EN-representation",
          "valueCode" : "ABC"
        }
      ],
      "family" : "Παπαδόπουλος",
      "_family" : {
        "extension" : [
          {
            "url" : "http://hl7.org/fhir/StructureDefinition/humanname-fathers-family",
            "valueString" : "Ὀρφεύς"
          },
          {
            "url" : "http://hl7.org/fhir/StructureDefinition/humanname-mothers-family",
            "valueString" : "Εὐρυδίκη"
          }
        ]
      },
      "given" : ["Γεώργιος"]
    },
    {
      "extension" : [
        {
          "url" : "http://hl7.org/fhir/StructureDefinition/iso21090-EN-representation",
          "valueCode" : "ABC"
        }
      ],
      "family" : "Papadópoulos",
      "given" : ["Geórgios"]
    }
  ],
  "gender" : "male",
  "birthDate" : "1961-02-28",
  "_birthDate" : {
    "extension" : [
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/patient-birthTime",
        "valueDateTime" : "1961-02-28T16:12:00+02:00"
      }
    ]
  },
  "multipleBirthInteger" : 1,
  "_multipleBirthInteger" : {
    "extension" : [
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/patient-multipleBirthTotal",
        "valuePositiveInt" : 2
      }
    ]
  },
  "communication" : [
    {
      "language" : {
        "coding" : [
          {
            "system" : "urn:ietf:bcp:47",
            "code" : "el-GR"
          }
        ],
        "text" : "Greek (Greece)"
      }
    }
  ]
}

```
