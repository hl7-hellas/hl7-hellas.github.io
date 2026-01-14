# Patient record example - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Patient record example**

## Example Patient: Patient record example

| |
| :--- |
| *Page standards status:*[Informative](http://hl7.org/fhir/R5/versions.html#std-process) |

# Γεώργιος (Ὀρφεύς) Παπαδόπουλος, male

| | |
| :--- | :--- |
| AMKA | 60121599819 |
| Born | 1960-12-15 @ 16:45 in Αθήνα, 105 51 |
| Address | Αλ. Συμεωνίδη 2, Θεσσαλονίκη 546 39 |
| Additional | 1st born out of 2 multiple births |



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "George-Papadopoulos",
  "meta" : {
    "profile" : [
      "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-patient",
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
            "code" : "NIIP",
            "display" : "National Insurance Payor Identifier (Payor)"
          }
        ]
      },
      "system" : "urn:oid:2.16.840.1.113883.2.25.3.4.1.1.2",
      "value" : "60121599819"
    }
  ],
  "name" : [
    {
      "text" : "Γεώργιος (Ὀρφεύς) Παπαδόπουλος",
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
    }
  ],
  "gender" : "male",
  "birthDate" : "1960-12-15",
  "_birthDate" : {
    "extension" : [
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/patient-birthTime",
        "valueDateTime" : "1960-12-15T16:45:00+02:00"
      }
    ]
  },
  "address" : [
    {
      "use" : "home",
      "line" : ["Αλ. Συμεωνίδη 2"],
      "city" : "Θεσσαλονίκη",
      "postalCode" : "546 39",
      "country" : "GR"
    }
  ],
  "multipleBirthInteger" : 1,
  "_multipleBirthInteger" : {
    "extension" : [
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/patient-multipleBirthTotal",
        "valuePositiveInt" : 2
      }
    ]
  }
}

```
