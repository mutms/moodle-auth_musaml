# authentik

Class `auth_musaml\local\provider\authentik`, verified against authentik 2026.11.1.

Metadata URL: `https://<host>/api/v3/providers/saml/<provider id>/metadata/?download`,
see below.

## What the class does

- Detects authentik from the SSO URL `.../application/saml/<slug>/`. The entity ID can be
  overridden, the SSO URL cannot.
- Uses the `http://schemas.goauthentik.io/2021/02/saml/uid` attribute as the user id.
- Prefills the username, email, given name and surname mappings.
- Splits the full name into a given name and a surname when authentik sends neither, see
  below.

## In authentik

1. Applications, Providers, **New Provider**, **SAML Provider from Metadata**. Give it a
   name, the implicit consent authorization flow, the `default-invalidation-flow`
   invalidation flow, and the service provider metadata downloaded from the
   **Identity providers** page of this plugin.
2. Edit the new provider:
   - Logout Method: **Front-channel native**
   - tick **Sign logout requests** and **Sign logout response**
3. Applications, Applications, Create, and select the provider.
4. Optional, for exact names: add two SAML property mappings, with the expressions the
   [authentik documentation](https://docs.goauthentik.io/add-secure-apps/providers/saml/#custom-saml-property-mappings)
   gives, and add them to the provider:

   | SAML attribute name                                              | Expression                               |
   |------------------------------------------------------------------|------------------------------------------|
   | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname` | `return request.user.name.split(" ", 1)[0]` |
   | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname`   | `return request.user.name.rsplit(" ", 1)[-1]` |

5. On the provider page, copy the URL of the **Download** metadata button, see below.

## Quirks

**The metadata link redirects.** The metadata URL of an application,
`/application/saml/<slug>/metadata/`, redirects to the API URL of its provider. The plugin
refuses redirected metadata, so paste the final `/api/v3/providers/saml/<id>/metadata/?download`
address. It changes when the provider is deleted and created again.

**Only the full name is sent.** The built-in property mappings send the name as one
string, and accounts cannot be created without a first name. When neither a given name
nor a surname attribute arrives, the class takes the first word of the full name as the
given name and the rest as the surname, so "Jan van der Berg" becomes Jan and
van der Berg. A single word is a given name only. Sites with their own mappings get their
values, the class never splits then.

**Logout needs three changes.** With the defaults a Moodle logout ends the Moodle session
only: the `default-provider-invalidation-flow` keeps the authentik session, the iframe
logout method leaves the browser on authentik, and logout messages are not signed, which
the plugin rejects. The settings in steps 1 and 2 make single logout work in both
directions.

Assertions are encrypted with AES256-GCM when the metadata offers an encryption
certificate, the plugin accepts them.

## More information

- [SAML provider](https://docs.goauthentik.io/add-secure-apps/providers/saml/), property
  mappings and the name split expressions.
- [Create a SAML provider](https://docs.goauthentik.io/add-secure-apps/providers/saml/create-saml-provider/),
  including the import from service provider metadata.
- [SAML single logout](https://docs.goauthentik.io/add-secure-apps/providers/saml/saml_single_logout/)
  and [choosing the logout behaviour](https://docs.goauthentik.io/add-secure-apps/providers/single-logout/#choose-the-logout-behavior-for-a-provider).
