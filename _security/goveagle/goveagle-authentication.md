---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GovEagle Authentication
name_suffix: Authentication
oauth_flows: []
overview: GovEagle declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: GovEagle
provider_slug: goveagle
scheme_count: 2
schemes:
- format: 'Authorization: Bearer ge_scim_…'
  header: Authorization
  in: header
  issuance: Created by a GovEagle admin on the User provisioning step (Settings); the secret token is shown once.
  lifetime: one year ("It is shown once and expires after one year.")
  name: scimBearer
  non_interactive: true
  revocation: Turn off provisioning revokes every token.
  rotation: Up to two active tokens at once, enabling gap-free rotation; Rotate issues a new token, Revoke on the old one takes effect immediately. From 90 days before expiry the token row shows a warning; no reminder emails are sent.
  scheme: bearer
  surface: SCIM 2.0 provisioning (https://api.goveagle.com/scim/v2/<organization id>)
  token_prefix: ge_scim_
  type: http
- docs: https://help.goveagle.com/docs/setting-up-single-sign-on-sso
  name: ssoOpenIdConnect
  note: Admins register a Microsoft Entra ID app (OpenID permissions email, offline_access, openid, profile) and enter Client ID, Tenant ID, Client Secret Value and the OpenID Connect Metadata URL in Settings > Single Sign-On.
  surface: End-user single sign-on to the GovEagle web app (not an API scheme)
  type: openIdConnect
slug: goveagle-authentication
source_filename: goveagle-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://help.goveagle.com/docs/scim-provisioning-guide.md\ndocs: https://help.goveagle.com/docs/scim-provisioning-guide\nnote: GovEagle publishes no general developer API. The one documented programmatic surface is its SCIM 2.0 provisioning endpoint, consumed by identity providers. End-user sign-in is SSO (OpenID Connect via Microsoft Entra ID) and is not an API credential.\nschemes:\n- name: scimBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer ge_scim_…'\n  token_prefix: ge_scim_\n  surface: SCIM 2.0 provisioning (https://api.goveagle.com/scim/v2/<organization id>)\n  issuance: Created by a GovEagle admin on the User provisioning step (Settings); the secret token is shown once.\n  lifetime: one year (\"It is shown once and expires after one year.\")\n  rotation: Up to two active tokens at once, enabling gap-free rotation; Rotate issues a new token, Revoke on the\
  \ old one takes effect immediately. From 90 days before expiry the token row shows a warning; no reminder emails are sent.\n  revocation: Turn off provisioning revokes every token.\n  non_interactive: true\n- name: ssoOpenIdConnect\n  type: openIdConnect\n  surface: End-user single sign-on to the GovEagle web app (not an API scheme)\n  docs: https://help.goveagle.com/docs/setting-up-single-sign-on-sso\n  note: Admins register a Microsoft Entra ID app (OpenID permissions email, offline_access, openid, profile) and enter Client ID, Tenant ID, Client Secret Value and the OpenID Connect Metadata URL in Settings > Single Sign-On.\n"
source_yaml_url: https://artifacts.apis.io/goveagle/authentication/goveagle-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Government Contracting
- Artificial Intelligence
- Proposals
- Business Development
- Federal Government
- FedRAMP
---
