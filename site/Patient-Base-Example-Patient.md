# Patient example: Greek base with AMKA - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Patient example: Greek base with AMKA**

## Example Patient: Patient example: Greek base with AMKA

| |
| :--- |
| *Page standards status:*[Informative](http://hl7.org/fhir/R5/versions.html#std-process) |

Profiles: [Patient: Greek base recommendations](StructureDefinition-base-greek-patient.md), [Patient (EU base)](http://hl7.eu/fhir/base-r5/0.1.0/StructureDefinition-patient-eu.html)

Anonymous Patient (no stated gender), DoB Unknown ( Social Security number: 01018022432 (use: official, ))

-------



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "Base-Example-Patient",
  "meta" : {
    "profile" : [
      "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/StructureDefinition/base-greek-patient",
      "http://hl7.eu/fhir/base-r5/StructureDefinition/patient-eu"
    ]
  },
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
  ]
}

```
