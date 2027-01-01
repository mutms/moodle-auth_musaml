# Keycloak

Class `auth_musaml\local\provider\keycloak`, verified against Keycloak 26.4.

Metadata URL: `https://<host>/realms/<realm>/protocol/saml/descriptor`

## What the class does

- Detects a realm from the entity ID `.../realms/<name>` or an SSO URL containing `/protocol/saml`.
- Uses the NameID as the user id, Keycloak has no permanent id attribute.
- Requests the persistent NameID format, see below.
- Allows repeated attribute names, see below.
- Prefills `username`, `email`, `firstName` and `lastName` mappings.

## In Keycloak

1. Create a client from the service provider metadata URL, Clients, Import client.
2. Add protocol mappers for `username`, `email`, `firstName` and `lastName`,
   Keycloak sends no attributes without them.
3. Set Encryption to off, or set the algorithms as described below.

## Quirks

**NameID is the username by default.** A username can be renamed and reused, so the
class asks for the persistent format, which makes Keycloak send an opaque `G-...`
identifier. Leave "Force name ID format" off in the client so the request is honoured.

**Every realm sends roles.** The built in `role_list` client scope sends one attribute
named `Role` per role. php-saml rejects repeated attribute names, so the class turns
that check off for Keycloak. Removing the scope from the client works too.

**Encryption defaults are rejected.** With an encryption certificate in the service
provider metadata, Keycloak encrypts assertions with the XML Encryption 1.1 RSA-OAEP
algorithm and declares its mask generation function in an element that the php-saml
schemas do not know, so the response is rejected as not matching
`saml-schema-protocol-2.0.xsd`. In the client's advanced settings set the Encryption
key algorithm to `rsa-oaep-mgf1p` and the digest to `SHA-256`; the mask generation
setting is not used with that algorithm. Turning client encryption off works too.
