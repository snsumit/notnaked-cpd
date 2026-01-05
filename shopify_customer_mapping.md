# Shopify Customer API → CDP Mapping

---

## Identity Mapping

| Shopify | CDP |
|------|-----|
| id | PARTY.EXTERNAL_ID |
| state | PARTY.STATUS_ID |
| created_at | PARTY.CREATED_DATE |
| updated_at | PARTY.LAST_UPDATED_DATE |
| first_name | PERSON.FIRST_NAME |
| last_name | PERSON.LAST_NAME |

---

## Email Mapping

| Shopify | CDP |
|------|-----|
| email | CONTACT_MECH.INFO_STRING |
| verified_email | Ignored (informational only) |

---

## Phone Mapping

| Shopify | CDP |
|------|-----|
| phone | TELECOM_NUMBER.CONTACT_NUMBER |

---

## Address Mapping (Multi-valued)

Each Shopify address creates:
- One CONTACT_MECH (POSTAL_ADDRESS)
- One PARTY_CONTACT_MECH
- Multiple PARTY_CONTACT_MECH_PURPOSE entries

| Shopify Address Field | CDP Column |
|----------------------|-----------|
| address1 | ADDRESS1 |
| address2 | ADDRESS2 |
| city | CITY |
| province | STATE_PROVINCE |
| zip | POSTAL_CODE |
| country | COUNTRY |
| default=true | PRIMARY_LOCATION |

---

## Marketing Consent Mapping

| Shopify | CDP |
|------|-----|
| email_marketing_consent | COMMUNICATION_EVENT (EMAIL_COMMUNICATION) |
| sms_marketing_consent | COMMUNICATION_EVENT (SMS_COMMUNICATION) |
| consent_updated_at | DATETIME_STARTED |
| state=subscribed | REASON_ENUM_ID = OPT_IN |

---

## Metadata

| Shopify | CDP |
|------|-----|
| tags | PARTY_ATTRIBUTE (SHOPIFY_TAGS) |

---

## Notes

- Multiple addresses supported natively
- Consent history preserved via COMMUNICATION_EVENT
- Shopify ID stored in PARTY.EXTERNAL_ID
- Orders and spend data handled by OMS
