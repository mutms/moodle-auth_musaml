# Authgear

Class `auth_musaml\local\provider\authgear`, verified against the open source Authgear
server 2026-12-24.0.

Metadata URL: `https://<host>/saml2/metadata/<client_id>`, one per application.

## What the class does

- Detects Authgear from the SSO URL `.../saml2/login/<client_id>`. The entity ID is
  configurable and defaults to `urn:<app id>.localhost`, so it says nothing.
- Uses the `sub` attribute as the user id, it is permanent and always sent.
- Prefills `username`, `email`, `firstName` and `lastName` mappings.

## In Authgear

1. Create an application and turn SAML 2.0 on for it, the client ID of the application
   is the last part of every SAML URL.
2. Give it the service provider metadata, or set the values by hand:
   - Assertion consumer service URL: `https://<site>/auth/musaml/endpoints/acs.php`
   - Audience: the entity ID, `https://<site>/auth/musaml/metadata.php`
   - Single logout: enabled, callback URL `https://<site>/auth/musaml/endpoints/sls.php`,
     HTTP-Redirect binding
   - NameID format: unspecified, NameID attribute: user ID
3. Define the attributes. The SAML form has no place for them, they go in the project
   configuration: Advanced, Edit Config, then under the `saml.service_providers` entry with
   the `client_id` of the application add:

   ```yaml
   attributes:
     definitions:
       - name: username
       - name: email
       - name: firstName
       - name: lastName
     mappings:
       - from: {user_profile: {pointer: /email}}
         to: {saml_attribute: username}
       - from: {user_profile: {pointer: /email}}
         to: {saml_attribute: email}
       - from: {user_profile: {pointer: /given_name}}
         to: {saml_attribute: firstName}
       - from: {user_profile: {pointer: /family_name}}
         to: {saml_attribute: lastName}
   ```

   The portal warns that a broken configuration can take the project down, copy the
   content before editing. Self-hosted servers read the same YAML from `authgear.yaml`.

## Quirks

**Attributes are off by default.** Without the configuration above Authgear sends the
`sub` attribute and the NameID only. That is enough to log in mapped users, but not to
create accounts automatically or to synchronise names.

**The NameID is not always the user id.** The application may send the email address or
the phone number as NameID, both change. `sub` is the user id whatever the NameID is.

**Only two NameID formats exist.** Unspecified and email address, there is no persistent
format. The unspecified format the plugin requests is always accepted.

Single logout works in both directions.

## More information

- [Single Sign-on with SAML](https://docs.authgear.com/get-started/single-sign-on-with-saml),
  the Authgear guide for setting up an application in the portal.
- [User profile](https://docs.authgear.com/integration/user-profiles/user-profile), the
  fields a mapping can point to, such as `/email`, `/given_name` and `/family_name`.
- [SAML specification](https://github.com/authgear/authgear-server/blob/main/docs/specs/saml.md)
  of the Authgear server, the complete reference for NameID, attributes, templates and
  single logout.

## Automated tests

Authgear keeps service providers in its project configuration, which the tests cannot
reach, so they cannot register this site themselves. Register the test site and a user first. In an
[mpd](https://github.com/mutms/mpd) VM the `authgear` service and its `authgear-admin`
helper do that:

```
authgear-admin --saml-sp <client_id> https://<behat site>/auth/musaml/metadata.php \
    https://<behat site>/auth/musaml/endpoints/acs.php \
    https://<behat site>/auth/musaml/endpoints/sls.php
authgear-admin --user testuser1@example.com 'Test-User-Pass1!' Authgear Tester
```

The user must be called Authgear Tester, the Behat feature checks the name. Then add four
constants to `config.php`:

```php
define('TEST_AUTH_MUSAML_AUTHGEAR_URL', 'https://authgear.example.com');
define('TEST_AUTH_MUSAML_AUTHGEAR_CLIENTID', '<client_id>');
define('TEST_AUTH_MUSAML_AUTHGEAR_USERNAME', 'testuser1@example.com');
define('TEST_AUTH_MUSAML_AUTHGEAR_PASSWORD', 'Test-User-Pass1!');
```

PHPUnit only reads the metadata, so any registered client ID works. The Behat feature,
tagged `@auth_musaml_authgear`, logs in through the registered site, so parallel Behat
runs each need their own service provider and cannot share these constants.
