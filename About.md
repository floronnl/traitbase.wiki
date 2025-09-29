# `/api/habitatClassesTaxa` Endpoint

## Overview
This endpoint provides information about habitat classifications and codes for taxa. It can be filtered by taxon group and supports multiple output formats (JSON, CSV).

**Purpose:**  
- Retrieve habitat data for a given taxon group.
- Support downstream applications or analyses with structured habitat information.

---

### Query Parameters

| Parameter      | Type     | Required | Description |
|----------------|---------|----------|-------------|
| taxonGroup     | string  | Yes      | The taxonomic group to filter by (e.g., "Reptielen") |
| format         | string  | No       | Output format. Options: `json` (default), `csv` |

**Example:**
GET https://yourdomain/api/habitatClassesTaxa?taxonGroup=Reptielen&format=json

## Response Structure

| Field                  | Type     | Description |
|------------------------|---------|-------------|
| habitatClassification   | string  | Classification of the habitat |
| habitatCode             | string  | Code of the habitat |
| habitatDescription      | string  | Textual description of the habitat |
| taxonCategory           | string  | Category of the taxon |
| extraInfo               | string  | Any additional info |
| scientificName          | string  | Scientific name of the taxon |
| vernacularName          | string  | Common name of the taxon |
| threatStatus            | string  | Conservation status (e.g., "KW") |
| ndffIdentity            | string  | NDFF identity number if available |
| taxaGroup               | string  | Taxonomic group |

**Example JSON Response:**
```json
[
  {
    "habitatClassification": "Heathlands",
    "habitatCode": "H1",
    "habitatDescription": "Dry, sandy heathlands",
    "taxonCategory": "Reptile",
    "extraInfo": null,
    "scientificName": "Vipera berus",
    "vernacularName": "Adder",
    "threatStatus": "KW",
    "ndffIdentity": "12345",
    "taxaGroup": "Reptielen"
  }
]