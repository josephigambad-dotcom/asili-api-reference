# API Reference: Asili Ethical Sourcing & Product Origin Service

**Asili** (from the Swahili word for *"origin"*) is a global product intelligence API that provides transparent sourcing data for consumer goods. By scanning a product barcode, users and applications can retrieve a full ethical profile — covering country of origin, labour practices, environmental impact, and geopolitical classifications.

Asili is built for developers creating conscious consumer applications, NGO transparency tools, retail integrations, and civic technology platforms.

---

## Table of Contents

1. [Core Data Schemas](#1-core-data-schemas)
   - [Product Schema](#11-product-schema)
   - [Ethical Profile Schema](#12-ethical-profile-schema)
   - [User Preference Schema](#13-user-preference-schema)
2. [API Endpoint Reference](#2-api-endpoint-reference)
   - [Barcode Lookup](#get-productsbarcode)
   - [Full Ethical Profile](#get-productsbarcodeethhical-profile)
   - [Create or Update User Preferences](#put-usersuser_idpreferences)
   - [Evaluate Product Against User Preferences](#post-productsbarcodeevaluate)
3. [Python SDK Example: Scanning a Product](#3-python-sdk-example-scanning-a-product)
4. [Flag Reference](#4-flag-reference)

---

## 1. Core Data Schemas

### 1.1 Product Schema

The foundational record for every product in the Asili database, identified by its global barcode.

| Field | Type | Description | Notes |
|---|---|---|---|
| `barcode` | String | The product's global barcode identifier. | EAN-13 or UPC-A format. Primary key, read-only. |
| `product_name` | String | Commercial name of the product. | Max 255 characters. |
| `brand` | String | The brand or label under which the product is sold. | May differ from manufacturer. |
| `manufacturer` | String | The legal entity responsible for production. | |
| `country_of_origin` | String | The primary country where the product is manufactured. | ISO 3166-1 alpha-2 country code (e.g. `"KE"`, `"US"`, `"CN"`). |
| `manufacturing_regions` | Array (String) | Additional countries involved in the supply chain. | ISO 3166-1 alpha-2 codes. |
| `category` | Enum (String) | Product classification. | Accepts: `"Food"`, `"Electronics"`, `"Apparel"`, `"Household"`, `"Pharmaceutical"`, `"Other"`. |
| `is_necessity` | Boolean | Flags whether the product is considered an essential good. | Helps users make informed exceptions to their preferences. |
| `last_verified` | Timestamp | Date the product record was last reviewed and confirmed. | ISO 8601 format. |

---

### 1.2 Ethical Profile Schema

The ethical profile is the core of the Asili service. It aggregates data from international labour organisations, environmental bodies, and geopolitical monitoring sources to produce a structured flag set for each product.

| Field | Type | Description | Notes |
|---|---|---|---|
| `barcode` | String | Links the profile to its product record. | |
| `geopolitical_flags` | Array (Object) | Active geopolitical concerns associated with the country of origin. | See [Flag Reference](#4-flag-reference). |
| `labour_flags` | Array (Object) | Labour practice concerns identified in the supply chain. | See [Flag Reference](#4-flag-reference). |
| `environmental_flags` | Array (Object) | Environmental impact concerns. | See [Flag Reference](#4-flag-reference). |
| `origin_disputed` | Boolean | Indicates whether the product's stated country of origin is contested. | |
| `data_confidence` | Enum (String) | Reliability rating of the sourcing data. | Accepts: `"High"`, `"Medium"`, `"Low"`, `"Unverified"`. |
| `sources` | Array (String) | URLs or identifiers of the data sources used to compile this profile. | |
| `profile_updated` | Timestamp | Date the ethical profile was last updated. | ISO 8601 format. |

---

### 1.3 User Preference Schema

Registered users can configure a personal preference profile that defines which ethical flags they wish to be alerted to or act upon. The API uses this profile to evaluate products on behalf of the user.

| Field | Type | Description | Notes |
|---|---|---|---|
| `user_id` | String | Unique identifier for the user. | Read-only, system-generated. |
| `opted_out_countries` | Array (String) | Countries of origin the user wishes to avoid. | ISO 3166-1 alpha-2 codes. |
| `flagged_geopolitical` | Array (String) | Geopolitical flag types the user wishes to be warned about. | See [Flag Reference](#4-flag-reference). |
| `flagged_labour` | Array (String) | Labour flag types the user wishes to be warned about. | See [Flag Reference](#4-flag-reference). |
| `flagged_environmental` | Array (String) | Environmental flag types the user wishes to be warned about. | See [Flag Reference](#4-flag-reference). |
| `allow_necessity_override` | Boolean | If `true`, necessity goods bypass the user's opt-out preferences with a warning. | Default: `true`. |
| `preference_updated` | Timestamp | Date the user's preferences were last modified. | ISO 8601 format. |

---

## 2. API Endpoint Reference

**Base URL:** `https://api.asili.io/v1/`

**Authentication:** All endpoints require a valid API key passed in the request header:
```
Authorization: Bearer your_api_key
```

---

### `GET /products/{barcode}`

Retrieves the core product record for a given barcode.

**Path Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `barcode` | String | Yes | The EAN-13 or UPC-A barcode of the product. |

**Example Response — `200 OK`**

```json
{
  "barcode": "5900259128217",
  "product_name": "Organic Arabica Coffee Beans 500g",
  "brand": "Dormans",
  "manufacturer": "Dormans Coffee Ltd.",
  "country_of_origin": "KE",
  "manufacturing_regions": ["KE", "ET"],
  "category": "Food",
  "is_necessity": false,
  "last_verified": "2026-01-10T08:00:00Z"
}
```

**Error Responses**

| Status Code | Meaning |
|---|---|
| `404 Not Found` | Barcode does not exist in the Asili database. |
| `401 Unauthorized` | Invalid or missing API key. |

---

### `GET /products/{barcode}/ethical-profile`

Retrieves the full ethical profile for a product, including all active geopolitical, labour, and environmental flags.

**Path Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `barcode` | String | Yes | The EAN-13 or UPC-A barcode of the product. |

**Example Response — `200 OK`**

```json
{
  "barcode": "5900259128217",
  "geopolitical_flags": [],
  "labour_flags": [
    {
      "flag_type": "LOW_WAGE_RISK",
      "severity": "Medium",
      "description": "Coffee farming regions in the supply chain have documented low wage risk.",
      "source": "https://knowthechain.org"
    }
  ],
  "environmental_flags": [
    {
      "flag_type": "WATER_STRESS_REGION",
      "severity": "Low",
      "description": "Parts of the supply chain operate in water-stressed agricultural zones.",
      "source": "https://www.wri.org/aqueduct"
    }
  ],
  "origin_disputed": false,
  "data_confidence": "Medium",
  "sources": [
    "https://knowthechain.org",
    "https://www.wri.org/aqueduct",
    "https://open.fda.gov"
  ],
  "profile_updated": "2026-02-01T12:00:00Z"
}
```

---

### `PUT /users/{user_id}/preferences`

Creates or updates the ethical preference profile for a registered user.

**Path Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_id` | String | Yes | The unique ID of the user. |

**Request Body**

```json
{
  "opted_out_countries": ["IL", "RU"],
  "flagged_geopolitical": ["ACTIVE_CONFLICT", "SANCTIONS"],
  "flagged_labour": ["CHILD_LABOUR", "FORCED_LABOUR"],
  "flagged_environmental": ["DEFORESTATION_LINKED", "CONFLICT_MINERALS"],
  "allow_necessity_override": true
}
```

**Example Response — `200 OK`**

```json
{
  "message": "Preferences updated successfully.",
  "user_id": "USR-00487-KE",
  "preference_updated": "2026-03-18T09:45:00Z"
}
```

---

### `POST /products/{barcode}/evaluate`

Evaluates a product's ethical profile against a specific user's saved preferences, returning a clear recommendation.

**Path Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `barcode` | String | Yes | The barcode of the product to evaluate. |

**Request Body**

| Field | Type | Required | Description |
|---|---|---|---|
| `user_id` | String | Yes | The ID of the user whose preferences to evaluate against. |

**Example Response — `200 OK`**

```json
{
  "barcode": "5900259128217",
  "user_id": "USR-00487-KE",
  "recommendation": "CAUTION",
  "triggered_flags": [
    {
      "flag_type": "LOW_WAGE_RISK",
      "category": "labour",
      "severity": "Medium"
    }
  ],
  "is_necessity": false,
  "necessity_override_applied": false,
  "message": "This product has triggered 1 flag matching your preferences. Review before purchasing."
}
```

**Recommendation Values**

| Value | Meaning |
|---|---|
| `"CLEAR"` | No flags match the user's preferences. Product aligns with the user's ethical criteria. |
| `"CAUTION"` | One or more Medium severity flags match the user's preferences. |
| `"AVOID"` | One or more High severity flags match the user's preferences. |
| `"AVOID – NECESSITY"` | High severity flags triggered, but the product is classified as a necessity good and the user has enabled necessity override. |

---

## 3. Python SDK Example: Scanning a Product

The following example demonstrates a complete product evaluation flow using the Asili Python SDK — from barcode scan to ethical recommendation.

```python
import asili_sdk

# Initialize the client
client = asili_sdk.Client(api_key="your_api_key")

def evaluate_product(barcode: str, user_id: str) -> dict:
    """
    Scans a product barcode and evaluates it against the user's
    ethical preference profile.

    :param barcode:  The EAN-13 or UPC-A product barcode.
    :param user_id:  The ID of the user whose preferences to apply.
    :return:         A recommendation dictionary from the Asili API.
    """

    try:
        # Step 1: Retrieve the base product record
        product = client.get_product(barcode)
        print(f"Product found: {product['product_name']} ({product['country_of_origin']})")

        # Step 2: Evaluate against the user's saved preferences
        evaluation = client.evaluate_product(
            barcode=barcode,
            user_id=user_id
        )

        recommendation = evaluation["recommendation"]
        flags_triggered = len(evaluation["triggered_flags"])

        print(f"Recommendation: {recommendation}")
        print(f"Flags triggered: {flags_triggered}")

        if flags_triggered > 0:
            for flag in evaluation["triggered_flags"]:
                print(f"  - [{flag['severity']}] {flag['flag_type']} ({flag['category']})")

        return evaluation

    except asili_sdk.ProductNotFoundError:
        print(f"Barcode {barcode} not found in the Asili database.")
        return {"status": "error", "message": "Product not found"}

    except asili_sdk.APIError as e:
        print(f"API Error: {e}")
        return {"status": "error", "message": str(e)}


# Run the evaluation
result = evaluate_product("5900259128217", "USR-00487-KE")

# Expected output:
# Product found: Organic Arabica Coffee Beans 500g (KE)
# Recommendation: CAUTION
# Flags triggered: 1
#   - [Medium] LOW_WAGE_RISK (labour)
```

---

## 4. Flag Reference

Flags are the core classification units of the Asili ethical profile system. Each flag has a `flag_type`, a `severity`, and a linked data source.

### Geopolitical Flags

| Flag Type | Description |
|---|---|
| `ACTIVE_CONFLICT` | The country of origin is engaged in an active armed conflict. |
| `OCCUPATION` | The country of origin is occupying internationally recognised territory. |
| `SANCTIONS` | The country of origin is subject to international sanctions. |
| `DISPUTED_TERRITORY` | The product's stated origin falls within a disputed or contested region. |

### Labour Flags

| Flag Type | Description |
|---|---|
| `CHILD_LABOUR` | Credible evidence of child labour in the product's supply chain. |
| `FORCED_LABOUR` | Credible evidence of forced or bonded labour in the supply chain. |
| `LOW_WAGE_RISK` | Supply chain operates in regions with documented below-living-wage risk. |
| `UNSAFE_CONDITIONS` | Documented occupational safety violations in manufacturing regions. |

### Environmental Flags

| Flag Type | Description |
|---|---|
| `CONFLICT_MINERALS` | Product contains minerals sourced from conflict-affected regions. |
| `DEFORESTATION_LINKED` | Supply chain has documented links to deforestation activity. |
| `WATER_STRESS_REGION` | Manufacturing occurs in regions experiencing significant water stress. |
| `HIGH_CARBON_FOOTPRINT` | Product has a verified above-average carbon footprint for its category. |

---

*Written by [Joseph Ng'endo](https://www.linkedin.com/in/joseph-ng-endo-90a982221/) · Docs-as-Code · Markdown · Git*
