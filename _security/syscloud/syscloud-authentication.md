---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication is required to access the SysCloud API endpoints securely. The SysCloud API supports the client_credentials grant.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SysCloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: SysCloud declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SysCloud
provider_slug: syscloud
scheme_count: 1
schemes:
- evidence: The SysCloud API supports the client_credentials grant, ensuring that only authorized clients can make requests.
  flows:
  - client_credentials
  how_to_obtain: Obtain the client id and client secret from the SysCloud app, in the SysCloud API section under the Account Management page.
  name: Client Credentials
  token_url: https://apis.syscloud.com/auth/token
  type: oauth2
slug: syscloud-authentication
source_filename: syscloud-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.syscloud.com/guides/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.syscloud.com/guides/authentication\nsources:\n- https://developers.syscloud.com/guides/authentication\n- https://help.syscloud.com/how-to-create-a-google-cloud-project-and-oauth-consent-screen-for-your-application-before-generating-oauth-credentials\n- https://help.syscloud.com/ja/how-do-i-fix-the-oauth-application-doesnt-have-required-scopes-error-for-google-admin-console-backup\n- https://help.syscloud.com/ja/how-do-i-resolve-the-oauth-credentials-are-invalid-or-deleted-error-for-google-chat-backup\ndescription: Authentication is required to access the SysCloud API endpoints securely. The SysCloud API supports the client_credentials grant.\nschemes:\n- type: oauth2\n  name: Client Credentials\n  evidence: The SysCloud API supports the client_credentials grant, ensuring that only authorized clients can make requests.\n  flows:\n  - client_credentials\n  token_url:\
  \ https://apis.syscloud.com/auth/token\n  how_to_obtain: Obtain the client id and client secret from the SysCloud app, in the SysCloud API section under the Account Management page.\ndocs: https://developers.syscloud.com/guides/authentication\n"
source_yaml_url: https://artifacts.apis.io/syscloud/authentication/syscloud-authentication.yml
summary_line: 1 scheme
tags:
- SaaS Backup
- Data Protection
- Cloud Security
- Identity and Access Management
- Compliance
---
