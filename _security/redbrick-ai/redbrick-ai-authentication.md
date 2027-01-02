---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: RedBrick AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: RedBrick AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: RedBrick AI
provider_slug: redbrick-ai
scheme_count: 3
schemes:
- description: API keys created in the dashboard under Integrations > API Keys and passed to redbrick.get_org/get_project(org_id, ..., api_key) or stored in a CLI profile via redbrick config. All API keys provide the equivalent of Org Admin permissions.
  lifecycle: API keys will be sunset in favor of service accounts in a future release.
  name: api-key
  scope: organization (Org Admin equivalent)
  type: apiKey
- description: redbrick.login() in the SDK or `redbrick login` in the CLI opens the browser to authenticate, supports single sign-on, and stores short-lived session credentials locally. Documented as the recommended method.
  name: browser-login
  type: interactive-session
- description: Organizations can configure SAML single sign-on for the web application; browser-based SDK/CLI login supports SSO.
  docs: https://app.redbrickai.com/docs/organizations/single-sign-on
  name: sso-saml
  type: saml
slug: redbrick-ai-authentication
source_filename: redbrick-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://app.redbrickai.com/docs/python-sdk/installation-and-api-keys
source_yaml: "name: RedBrick AI authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://app.redbrickai.com/docs/python-sdk/installation-and-api-keys\ndocs: https://app.redbrickai.com/docs/python-sdk/installation-and-api-keys\nsources:\n- https://app.redbrickai.com/docs/python-sdk/installation-and-api-keys\n- https://app.redbrickai.com/docs/dashboard/integrations\n- https://app.redbrickai.com/docs/organizations/single-sign-on\n- https://sdk.redbrickai.com/cli.html\nschemes:\n- name: api-key\n  type: apiKey\n  description: API keys created in the dashboard under Integrations > API Keys and passed to redbrick.get_org/get_project(org_id,\n    ..., api_key) or stored in a CLI profile via redbrick config. All API keys provide the equivalent of Org Admin\n    permissions.\n  scope: organization (Org Admin equivalent)\n  lifecycle: API keys will be sunset in favor of service accounts in a future release.\n- name: browser-login\n  type: interactive-session\n  description: redbrick.login()\
  \ in the SDK or `redbrick login` in the CLI opens the browser to authenticate, supports\n    single sign-on, and stores short-lived session credentials locally. Documented as the recommended method.\n- name: sso-saml\n  type: saml\n  description: Organizations can configure SAML single sign-on for the web application; browser-based SDK/CLI login\n    supports SSO.\n  docs: https://app.redbrickai.com/docs/organizations/single-sign-on\nbase_url: https://api.redbrickai.com\nnote: 'No public HTTP API reference is published: the documented programmatic surface is the redbrick-sdk Python\n  package and CLI, whose endpoint URL defaults to https://api.redbrickai.com. No OAuth scopes are documented.'\n"
source_yaml_url: https://artifacts.apis.io/redbrick-ai/authentication/redbrick-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Medical Imaging
- Radiology
- Data Annotation
- Healthcare AI
- DICOM
- Computer Vision
- SDK
---
