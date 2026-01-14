# Patient record example, missing name - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Patient record example, missing name**

## Example Patient: Patient record example, missing name

| |
| :--- |
| *Page standards status:*[Informative](http://hl7.org/fhir/R5/versions.html#std-process) |

# Temporarily Unknown, male

| | | | |
| :--- | :--- | :--- | :--- |
| AMKA | 60121599819 | | |
| Born | 1960-12-15 | | |
| Address | Temporarily Unknown | Additional | / |



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "No-Name-No-Address",
  "meta" : {
    "profile" : [
      "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/greek-patient",
      "http://hl7.eu/fhir/base-r5/StructureDefinition/patient-eu-core"
    ]
  },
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
      "extension" : [
        {
          "url" : "http://hl7.org/fhir/StructureDefinition/data-absent-reason",
          "valueCode" : "temp-unknown"
        }
      ],
      "text" : "Name is unknown"
    }
  ],
  "gender" : "male",
  "birthDate" : "1960-12-15",
  "address" : [
    {
      "extension" : [
        {
          "url" : "http://hl7.org/fhir/StructureDefinition/data-absent-reason",
          "valueCode" : "temp-unknown"
        }
      ],
      "text" : "Address is unknown"
    }
  ]
}

```
