# Practitioner specialty concepts - GR FHIR Base and Core Implementation Guide v0.0.1-draft

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Practitioner specialty concepts**

## CodeSystem: Practitioner specialty concepts 

| | | |
| :--- | :--- | :--- |
| *Official URL*:https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/CodeSystem/cs-practitioner-specialty | *Version*:0.0.1-draft | |
| *Standards status:*[Draft](http://hl7.org/fhir/R5/versions.html#std-process) | [Maturity Level](http://hl7.org/fhir/versions.html#maturity): 0 | *Computable Name*:Practitioner_Specialty |
| **Copyright/Legal**: HL7 Hellas | | |

 
Concepts defining practitioner's specialty 

 This Code system is referenced in the content logical definition of the following value sets: 

* [Practitioner_Specialties](ValueSet-vs-practitioner-specialty.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-practitioner-specialty",
  "extension" : [
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
      "valueInteger" : 0,
      "_valueInteger" : {
        "extension" : [
          {
            "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-conformance-derivedFrom",
            "valueCanonical" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/ImplementationGuide/hl7.fhir.gr.base-and-core-r5"
          }
        ]
      }
    },
    {
      "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
      "valueCode" : "draft",
      "_valueCode" : {
        "extension" : [
          {
            "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-conformance-derivedFrom",
            "valueCanonical" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/ImplementationGuide/hl7.fhir.gr.base-and-core-r5"
          }
        ]
      }
    }
  ],
  "url" : "https://hl7-hellas.gr/fhir/hl7-fhir-gr-base-and-core-r5/CodeSystem/cs-practitioner-specialty",
  "version" : "0.0.1-draft",
  "name" : "Practitioner_Specialty",
  "title" : "Practitioner specialty concepts",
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
  "description" : "Concepts defining practitioner's specialty",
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
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 50,
  "concept" : [
    {
      "code" : "1",
      "display" : "ΑΛΛΕΡΓΙΟΛΟΓΟΣ",
      "definition" : "ΑΛΛΕΡΓΙΟΛΟΓΟΣ"
    },
    {
      "code" : "3",
      "display" : "ΓΑΣΤΡΕΝΤΕΡΟΛΟΓΟΣ",
      "definition" : "ΓΑΣΤΡΕΝΤΕΡΟΛΟΓΟΣ"
    },
    {
      "code" : "4",
      "display" : "ΓΕΝΙΚΗ/ΟΙΚΟΓΕΝΕΙΑΚΗ ΙΑΤΡΙΚΗ",
      "definition" : "ΓΕΝΙΚΗ/ΟΙΚΟΓΕΝΕΙΑΚΗ ΙΑΤΡΙΚΗ"
    },
    {
      "code" : "5",
      "display" : "ΜΑΙΕΥΤΗΡΑΣ-ΓΥΝΑΙΚΟΛΟΓΟΣ",
      "definition" : "ΜΑΙΕΥΤΗΡΑΣ-ΓΥΝΑΙΚΟΛΟΓΟΣ"
    },
    {
      "code" : "6",
      "display" : "ΔΕΡΜΑΤΟΛΟΓΟΣ-ΑΦΡΟΔΙΣΙΟΛΟΓΟΣ",
      "definition" : "ΔΕΡΜΑΤΟΛΟΓΟΣ-ΑΦΡΟΔΙΣΙΟΛΟΓΟΣ"
    },
    {
      "code" : "7",
      "display" : "ΕΛΕΓΚΤΗΣ",
      "definition" : "ΕΛΕΓΚΤΗΣ"
    },
    {
      "code" : "8",
      "display" : "ΕΝΔΟΚΡΙΝΟΛΟΓΙΑ - ΔΙΑΒΗΤΗΣ - ΜΕΤΑΒΟΛΙΣΜΟΣ",
      "definition" : "ΕΝΔΟΚΡΙΝΟΛΟΓΙΑ - ΔΙΑΒΗΤΗΣ - ΜΕΤΑΒΟΛΙΣΜΟΣ"
    },
    {
      "code" : "9",
      "display" : "ΚΑΡΔΙΟΛΟΓΟΣ",
      "definition" : "ΚΑΡΔΙΟΛΟΓΟΣ"
    },
    {
      "code" : "10",
      "display" : "ΝΕΥΡΟΛΟΓΟΣ",
      "definition" : "ΝΕΥΡΟΛΟΓΟΣ"
    },
    {
      "code" : "11",
      "display" : "ΟΡΘΟΠΕΔΙΚΟΣ",
      "definition" : "ΟΡΘΟΠΕΔΙΚΟΣ"
    },
    {
      "code" : "12",
      "display" : "ΟΥΡΟΛΟΓΟΣ",
      "definition" : "ΟΥΡΟΛΟΓΟΣ"
    },
    {
      "code" : "13",
      "display" : "ΟΦΘΑΛΜΙΑΤΡΟΣ",
      "definition" : "ΟΦΘΑΛΜΙΑΤΡΟΣ"
    },
    {
      "code" : "14",
      "display" : "ΠΑΘΟΛΟΓΟΣ",
      "definition" : "ΠΑΘΟΛΟΓΟΣ"
    },
    {
      "code" : "15",
      "display" : "ΠΑΙΔΙΑΤΡΟΣ",
      "definition" : "ΠΑΙΔΙΑΤΡΟΣ"
    },
    {
      "code" : "16",
      "display" : "ΠΝΕΥΜΟΝΟΛΟΓΟΣ-ΦΥΜΑΤΙΟΛΟΓΟΣ",
      "definition" : "ΠΝΕΥΜΟΝΟΛΟΓΟΣ-ΦΥΜΑΤΙΟΛΟΓΟΣ"
    },
    {
      "code" : "17",
      "display" : "ΡΕΥΜΑΤΟΛΟΓΟΣ",
      "definition" : "ΡΕΥΜΑΤΟΛΟΓΟΣ"
    },
    {
      "code" : "18",
      "display" : "ΦΑΡΜΑΚΟΠΟΙΟΣ",
      "definition" : "ΦΑΡΜΑΚΟΠΟΙΟΣ"
    },
    {
      "code" : "19",
      "display" : "ΧΕΙΡΟΥΡΓΟΣ",
      "definition" : "ΧΕΙΡΟΥΡΓΟΣ"
    },
    {
      "code" : "20",
      "display" : "ΨΥΧΙΑΤΡΟΣ",
      "definition" : "ΨΥΧΙΑΤΡΟΣ"
    },
    {
      "code" : "21",
      "display" : "ΩΤΟΡΙΝΟΛΑΡΥΓΓΟΛΟΓΟΣ",
      "definition" : "ΩΤΟΡΙΝΟΛΑΡΥΓΓΟΛΟΓΟΣ"
    },
    {
      "code" : "22",
      "display" : "ΑΓΓΕΙΟΧΕΙΡΟΥΡΓΟΣ",
      "definition" : "ΑΓΓΕΙΟΧΕΙΡΟΥΡΓΟΣ"
    },
    {
      "code" : "23",
      "display" : "ΑΙΜΑΤΟΛΟΓΟΣ",
      "definition" : "ΑΙΜΑΤΟΛΟΓΟΣ"
    },
    {
      "code" : "24",
      "display" : "ΑΚΤΙΝΟΔΙΑΓΝΩΣΤΗΣ",
      "definition" : "ΑΚΤΙΝΟΔΙΑΓΝΩΣΤΗΣ"
    },
    {
      "code" : "25",
      "display" : "ΑΚΤΙΝΟΘΕΡΑΠΕΥΤΗΣ-ΟΓΚΟΛΟΓΟΣ",
      "definition" : "ΑΚΤΙΝΟΘΕΡΑΠΕΥΤΗΣ-ΟΓΚΟΛΟΓΟΣ"
    },
    {
      "code" : "26",
      "display" : "ΑΝΑΙΣΘΗΣΙΟΛΟΓΟΣ",
      "definition" : "ΑΝΑΙΣΘΗΣΙΟΛΟΓΟΣ"
    },
    {
      "code" : "27",
      "display" : "ΓΝΑΘΟΠΡΟΣΩΠΙΚΟΣ ΧΕΙΡΟΥΡΓΟΣ",
      "definition" : "ΓΝΑΘΟΠΡΟΣΩΠΙΚΟΣ ΧΕΙΡΟΥΡΓΟΣ"
    },
    {
      "code" : "28",
      "display" : "ΙΑΤΡΙΚΗ ΤΗΣ ΕΡΓΑΣΙΑΣ",
      "definition" : "ΙΑΤΡΙΚΗ ΤΗΣ ΕΡΓΑΣΙΑΣ"
    },
    {
      "code" : "29",
      "display" : "ΙΑΤΡΟΔΙΚΑΣΤΗΣ",
      "definition" : "ΙΑΤΡΟΔΙΚΑΣΤΗΣ"
    },
    {
      "code" : "30",
      "display" : "ΙΑΤΡΙΚΗ ΤΗΣ ΔΗΜΟΣΙΑΣ ΥΓΕΙΑΣ",
      "definition" : "ΙΑΤΡΙΚΗ ΤΗΣ ΔΗΜΟΣΙΑΣ ΥΓΕΙΑΣ"
    },
    {
      "code" : "31",
      "display" : "ΚΥΤΤΑΡΟΛΟΓΟΣ",
      "definition" : "ΚΥΤΤΑΡΟΛΟΓΟΣ"
    },
    {
      "code" : "32",
      "display" : "ΜΙΚΡΟΒΙΟΛΟΓΟΣ",
      "definition" : "ΜΙΚΡΟΒΙΟΛΟΓΟΣ"
    },
    {
      "code" : "33",
      "display" : "ΝΕΥΡΟΧΕΙΡΟΥΡΓΟΣ",
      "definition" : "ΝΕΥΡΟΧΕΙΡΟΥΡΓΟΣ"
    },
    {
      "code" : "34",
      "display" : "ΝΕΦΡΟΛΟΓΟΣ",
      "definition" : "ΝΕΦΡΟΛΟΓΟΣ"
    },
    {
      "code" : "35",
      "display" : "ΟΔΟΝΤΙΑΤΡΟΣ",
      "definition" : "ΟΔΟΝΤΙΑΤΡΟΣ"
    },
    {
      "code" : "36",
      "display" : "ΟΡΘΟΔΟΝΤΙΚΟΣ",
      "definition" : "ΟΡΘΟΔΟΝΤΙΚΟΣ"
    },
    {
      "code" : "37",
      "display" : "ΠΑΘΟΛΟΓΟΑΝΑΤΟΜΟΣ",
      "definition" : "ΠΑΘΟΛΟΓΟΑΝΑΤΟΜΟΣ"
    },
    {
      "code" : "38",
      "display" : "ΧΕΙΡΟΥΡΓΟΣ ΠΑΙΔΩΝ",
      "definition" : "ΧΕΙΡΟΥΡΓΟΣ ΠΑΙΔΩΝ"
    },
    {
      "code" : "39",
      "display" : "ΠΑΙΔΟΨΥΧΙΑΤΡΟΣ",
      "definition" : "ΠΑΙΔΟΨΥΧΙΑΤΡΟΣ"
    },
    {
      "code" : "40",
      "display" : "ΠΛΑΣΤΙΚΟΣ ΧΕΙΡΟΥΡΓΟΣ",
      "definition" : "ΠΛΑΣΤΙΚΟΣ ΧΕΙΡΟΥΡΓΟΣ"
    },
    {
      "code" : "41",
      "display" : "ΦΥΣΙΚΗ ΙΑΤΡΙΚΗ-ΑΠΟΚΑΤΑΣΤΑΣΗΣ",
      "definition" : "ΦΥΣΙΚΗ ΙΑΤΡΙΚΗ-ΑΠΟΚΑΤΑΣΤΑΣΗΣ"
    },
    {
      "code" : "42",
      "display" : "ΧΕΙΡΟΥΡΓΟΣ ΘΩΡΑΚΟΣ",
      "definition" : "ΧΕΙΡΟΥΡΓΟΣ ΘΩΡΑΚΟΣ"
    },
    {
      "code" : "43",
      "display" : "ΠΙΣΤΟΠΟΙΗΤΙΚΟ ΓΕΝΙΚΗΣ ΙΑΤΡΙΚΗΣ",
      "definition" : "ΠΙΣΤΟΠΟΙΗΤΙΚΟ ΓΕΝΙΚΗΣ ΙΑΤΡΙΚΗΣ"
    },
    {
      "code" : "44",
      "display" : "ΝΕΥΡΟΛΟΓΟΣ-ΨΥΧΙΑΤΡΟΣ",
      "definition" : "ΝΕΥΡΟΛΟΓΟΣ-ΨΥΧΙΑΤΡΟΣ"
    },
    {
      "code" : "45",
      "display" : "ΠΑΘΟΛΟΓΟΣ-ΟΓΚΟΛΟΓΟΣ",
      "definition" : "ΠΑΘΟΛΟΓΟΣ-ΟΓΚΟΛΟΓΟΣ"
    },
    {
      "code" : "46",
      "display" : "ΙΑΤΡΙΚΗ ΒΙΟΠΑΘΟΛΟΓΙΑ",
      "definition" : "ΙΑΤΡΙΚΗ ΒΙΟΠΑΘΟΛΟΓΙΑ"
    },
    {
      "code" : "47",
      "display" : "ΚΛΙΝΙΚΗ ΧΗΜΕΙΑ",
      "definition" : "ΚΛΙΝΙΚΗ ΧΗΜΕΙΑ"
    },
    {
      "code" : "48",
      "display" : "ΠΥΡΗΝΙΚΟΣ ΙΑΤΡΟΣ",
      "definition" : "ΠΥΡΗΝΙΚΟΣ ΙΑΤΡΟΣ"
    },
    {
      "code" : "49",
      "display" : "ΑΝΕΥ",
      "definition" : "ΑΝΕΥ"
    },
    {
      "code" : "50",
      "display" : "ΑΚΤΙΝΟΔΙΑΓΝΩΣΤΗΣ - ΕΠΕΜΒΑΤΙΚΟΣ ΑΚΤΙΝΟΛΟΓΟΣ",
      "definition" : "ΑΚΤΙΝΟΔΙΑΓΝΩΣΤΗΣ - ΕΠΕΜΒΑΤΙΚΟΣ ΑΚΤΙΝΟΛΟΓΟΣ"
    },
    {
      "code" : "51",
      "display" : "ΙΑΤΡΙΚΗ ΓΕΝΕΤΙΚΗ",
      "definition" : "ΙΑΤΡΙΚΗ ΓΕΝΕΤΙΚΗ"
    }
  ]
}

```
