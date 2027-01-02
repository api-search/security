---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webengage-openapi-generated.yml
  format: yaml
  label: WebEngage API
  slug: webengage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webengage/openapi/_ae-authored/webengage-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: WebEngage Authentication
name_suffix: Authentication
oauth_flows: []
overview: WebEngage declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: WebEngage
provider_slug: webengage
scheme_count: 2
schemes:
- deprecation_text: Support for Personal API Keys will be discontinued soon. We recommend migrating to Service Accounts for continued API access.
  description: WebEngage follows Bearer Authentication Scheme for API access. A unique REST API key is automatically created for each WebEngage Account Admin. The token is valid for the entire lifetime of an Account Admin.
  header: 'Authorization: Bearer <YOUR_API_KEY>'
  name: Personal API key (Account Admin)
  scheme: bearer
  status: deprecating
  type: http
- description: Service accounts are the recommended way to authenticate WebEngage API calls; keys are generated from Manage Keys on the service account in the dashboard. Secondary keys can be generated for rotation.
  docs: https://knowledgebase.webengage.com/docs/service-accounts
  name: Service account key
  scheme: bearer
  source: https://docs.webengage.com/docs/catalog-upload-via-rest-api
  type: http
slug: webengage-authentication
source_filename: webengage-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.webengage.com/docs/rest-api-getting-started\ndocs: https://docs.webengage.com/docs/rest-api-getting-started\nschemes:\n- type: http\n  scheme: bearer\n  name: Personal API key (Account Admin)\n  header: 'Authorization: Bearer <YOUR_API_KEY>'\n  description: \"WebEngage follows Bearer Authentication Scheme for API access. A unique REST API key is automatically created for each WebEngage Account Admin. The token is valid for the entire lifetime of an Account Admin.\"\n  status: deprecating\n  deprecation_text: Support for Personal API Keys will be discontinued soon. We recommend migrating to Service Accounts for continued API access.\n- type: http\n  scheme: bearer\n  name: Service account key\n  description: Service accounts are the recommended way to authenticate WebEngage API calls; keys are generated from Manage Keys on the service account in the dashboard. Secondary keys can be generated for rotation.\n  docs:\
  \ https://knowledgebase.webengage.com/docs/service-accounts\n  source: https://docs.webengage.com/docs/catalog-upload-via-rest-api\naccount_scoping: Every endpoint path carries the account License Code (/v1/accounts/<YOUR_WEBENGAGE_LICENSE_CODE>/...); a wrong license code returns 404.\npermissions: REST API calls can be authenticated by using the key of only those Admins who have Account Management and Update Data permissions.\nrevocation: Admin/Manager or custom roles with Update Data Management permission can revoke a team member's API key; compromised keys can be replaced via Customer Success Manager or support@webengage.com.\n"
source_yaml_url: https://artifacts.apis.io/webengage/authentication/webengage-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketing Automation
- Customer Data Platform
- Customer Engagement
- Omnichannel Messaging
- Personalization
- Analytics
---
