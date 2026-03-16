# RevolutionEHR FHIR R4 — Postman Collection

A Postman collection for querying the [RevolutionEHR](https://www.revolutionehr.com) FHIR R4 API hosted on [DynamicFHIR](https://revolutionehr.dynamicfhir.com).

## Files

| File | Description |
|------|-------------|
| `RevolutionEHR_FHIR_R4.postman_collection.json` | Main Postman collection with all requests |
| `RevolutionEHR_FHIR_R4.postman_environment.json` | Environment variables template |

## Endpoints

| Resource | URL |
|----------|-----|
| FHIR R4 Base | `https://revolutionehr.dynamicfhir.com/fhir/r4` |
| Endpoints Registry | `https://revolutionehr.dynamicfhir.com/fhir/r4/endpoints` |
| Test Practice (Org) | `https://revolutionehr.dynamicfhir.com/fhir/r4/Organization/idWKhyMzI-h4cmkI-EVFjIuw` |
| Capability Statement | `https://revolutionehr.dynamicfhir.com/fhir/r4/metadata` |
| Auth Server | `https://revolutionehr-smart.dynamicfhir.com/core` |
| Token Endpoint | `https://revolutionehr-smart.dynamicfhir.com/core/connect/token` |
| OIDC Well-Known | `https://revolutionehr-smart.dynamicfhir.com/core/.well-known/openid-configuration` |

## Setup

### 1. Import into Postman

1. Open Postman
2. Click **Import** → select both JSON files
3. The collection and environment will appear in the sidebar

### 2. Configure Credentials

In the **RevolutionEHR FHIR R4 — Test Environment**, set:

```
client_id      →  your registered app client ID
client_secret  →  your app client secret (keep confidential)
```

> **Getting credentials:** Contact [partner-support@revolutionehr.com](mailto:partner-support@revolutionehr.com) to register your application and obtain OAuth2 credentials.

### 3. Authenticate

Run **`0. Authentication` → `Get Access Token — Client Credentials`**

The test script automatically saves the bearer token to `{{access_token}}`. All other requests use this token via the collection-level Bearer auth.

### 4. Test Connectivity

Run these in order:

1. **`1. Server Discovery` → `Get Capability Statement`** — confirm server is reachable
2. **`2. Organization` → `Get Test Practice Organization`** — confirm practice endpoint works
3. **`3. Patient Resources` → `Search All Patients`** — pull basic patient data

## Collection Structure

```
0. Authentication
   ├── Get SMART Configuration
   ├── Get SMART Configuration (FHIR well-known)
   ├── Get Access Token — Client Credentials     ← Run this first
   └── Get Access Token — Authorization Code (PKCE)

1. Server Discovery
   ├── Get Capability Statement (metadata)
   └── List All Endpoints

2. Organization (Test Practice)
   ├── Get Test Practice Organization            ← idWKhyMzI-h4cmkI-EVFjIuw
   └── Search Organizations

3. Patient Resources
   ├── Search All Patients                       ← auto-saves patient_id
   ├── Get Patient by ID
   ├── Search Patient — by Family Name
   ├── Search Patient — by Birthdate
   ├── Search Patient — by Identifier (MRN)
   └── Get Patient — Everything ($everything)

4. Clinical Resources
   ├── Conditions (Problems List)
   ├── Observations (Vitals & Results)
   ├── Medication Requests
   ├── Allergy Intolerances
   ├── Immunizations
   ├── Diagnostic Reports
   ├── Procedures
   ├── Encounters
   ├── Care Team
   ├── Care Plan
   └── Documents (DocumentReference)

5. Optometry-Specific Resources
   ├── Observations — Visual Acuity
   ├── Conditions — Eye Diagnoses
   └── Device (Glasses / Lenses)

6. Bulk Export (FHIR $export)
   ├── System-Level Bulk Export — Kick-off
   └── Check Bulk Export Status
```

## Authentication Details

RevolutionEHR uses **SMART on FHIR** OAuth2. Two flows are supported:

### Client Credentials (Backend Services)
For headless/automated integrations with no user interaction.

```
POST https://revolutionehr-smart.dynamicfhir.com/core/connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=...&client_secret=...&scope=system/*.read
```

### Authorization Code + PKCE (User-Facing Apps)
For apps that launch on behalf of a practitioner or patient. Use the Postman OAuth2 helper:

- **Auth URL:** `https://revolutionehr-smart.dynamicfhir.com/core/connect/authorize`
- **Token URL:** `https://revolutionehr-smart.dynamicfhir.com/core/connect/token`
- **Scopes:** `openid fhirUser offline_access patient/*.read launch/patient`
- **PKCE:** Enabled (SHA-256)

## Common FHIR Scopes

| Scope | Access |
|-------|--------|
| `system/*.read` | Read all resources (backend services) |
| `patient/*.read` | Read all resources for a specific patient |
| `patient/Patient.read` | Read Patient resources only |
| `openid fhirUser` | OIDC identity + FHIR user resource |
| `offline_access` | Refresh token support |
| `launch/patient` | Patient context for EHR launch |

## Notes

- The `{{patient_id}}` variable is auto-populated when running **Search All Patients**
- All clinical resource requests in folder 4 require `{{patient_id}}` to be set
- Optional query parameters are pre-configured but disabled — enable them as needed
- The collection uses Bearer token auth at the collection level; individual requests inherit it
- For production use, never commit `client_secret` to source control — use Postman Vault or environment secrets

## Resources

- [RevolutionEHR FHIR API Documentation](https://revolutionehr.dynamicfhir.com/dhit/basepractice/r4/Home/ApiDocumentation)
- [RevolutionEHR Standardized API Help Article](https://help.revehr.com/hc/en-us/articles/11465192746903)
- [SMART on FHIR App Launch Specification](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4 Specification](https://hl7.org/fhir/R4/)
- [Partner/App Registration](mailto:partner-support@revolutionehr.com)
