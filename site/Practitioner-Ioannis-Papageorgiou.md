# Practitioner record example - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Practitioner record example**

## Example Practitioner: Practitioner record example

| |
| :--- |
| *Page standards status:*[Informative](http://hl7.org/fhir/R5/versions.html#std-process) |

# Ιωάννης Παπαγεωργίου, male

| | |
| :--- | :--- |
| Medical license | dr-123-4567 |
| Specialities | * ΓΕΝΙΚΗ/ΟΙΚΟΓΕΝΕΙΑΚΗ ΙΑΤΡΙΚΗ
* ΠΑΘΟΛΟΓΟΣ
 |
| Address | Αλ. Συμεωνίδη 2, Θεσσαλονίκη 546 39 |
| Contact | * ioannis.papageorgiou@mail.com
* 2313301848
 |



## Resource Content

```json
{
  "resourceType" : "Practitioner",
  "id" : "Ioannis-Papageorgiou",
  "meta" : {
    "profile" : [
      "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-practitioner",
      "http://hl7.eu/fhir/base-r5/StructureDefinition/practitioner-eu-core"
    ]
  },
  "identifier" : [
    {
      "use" : "official",
      "type" : {
        "coding" : [
          {
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "MD",
            "display" : "Medical License number"
          }
        ]
      },
      "system" : "urn:oid:2.16.840.1.113883.2.25.3.4.1.1.3",
      "value" : "dr-123-4567"
    }
  ],
  "name" : [
    {
      "text" : "Ιωάννης Παπαγεωργίου",
      "family" : "Παπαγεωργίου",
      "given" : ["Ιωάννης"]
    }
  ],
  "telecom" : [
    {
      "system" : "email",
      "value" : "ioannis.papageorgiou@mail.com",
      "use" : "work"
    },
    {
      "system" : "phone",
      "value" : "2313301848",
      "use" : "work"
    }
  ],
  "gender" : "male",
  "address" : [
    {
      "use" : "work",
      "line" : ["Αλ. Συμεωνίδη 2"],
      "city" : "Θεσσαλονίκη",
      "postalCode" : "546 39",
      "country" : "GR"
    }
  ],
  "qualification" : [
    {
      "code" : {
        "coding" : [
          {
            "system" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/CodeSystem/cs-practitioner-specialty",
            "code" : "4",
            "display" : "ΓΕΝΙΚΗ/ΟΙΚΟΓΕΝΕΙΑΚΗ ΙΑΤΡΙΚΗ"
          }
        ]
      }
    },
    {
      "code" : {
        "coding" : [
          {
            "system" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/CodeSystem/cs-practitioner-specialty",
            "code" : "14",
            "display" : "ΠΑΘΟΛΟΓΟΣ"
          }
        ]
      }
    }
  ]
}

```
