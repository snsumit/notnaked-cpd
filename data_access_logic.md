# Data Access Logic – Customer Data Platform (CDP)

---

## Create Customer

function createCustomer(shopifyCustomer):
    validate shopifyCustomer.id
    validate email or phone

    if PARTY exists where EXTERNAL_ID = shopifyCustomer.id:
        return PARTY_ID

    create PARTY with:
        PART_TYPE_ID = PERSON
        STATUS_ID = mapped state
        EXTERNAL_ID = shopifyCustomer.id

    create PERSON
    create PARTY_ROLE (CUSTOMER)

    create email CONTACT_MECH and link to PARTY
    create phone CONTACT_MECH and link to PARTY

    for each address:
        create POSTAL_ADDRESS CONTACT_MECH
        link using PARTY_CONTACT_MECH_PURPOSE

    create COMMUNICATION_EVENT for email consent
    create COMMUNICATION_EVENT for sms consent

---

## Retrieve Customer

function getCustomer(shopifyCustomerId):
    find PARTY by EXTERNAL_ID
    load PERSON
    load CONTACT_MECH and ADDRESSES
    load COMMUNICATION_EVENT (consents)
    return aggregated customer object

---

## Update Customer

function updateCustomer(shopifyCustomer):
    update PARTY and PERSON
    sync email and phone
    sync addresses
    append new COMMUNICATION_EVENT if consent changed

---

## Delete Customer (Soft Delete)

function deleteCustomer(shopifyCustomerId):
    update PARTY.STATUS_ID = PARTY_DISABLED
    end-date contact mechanisms
