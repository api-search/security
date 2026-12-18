---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DataShare Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataShare declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DataShare
provider_slug: datashare
scheme_count: 1
schemes:
- credentials:
  - DATASHARE_PRIVATE_KEY
  - DATASHARE_ORGANIZATION_ID
  description: A backend handler mints a per-end-user token by calling createEndUserToken() from @datashare/react with a customer privateKey (DATASHARE_PRIVATE_KEY) and organizationId (DATASHARE_ORGANIZATION_ID), then returns { endUserToken } to the frontend DataShareProvider.
  evidence: https://github.com/datashare-public/sasspay-demo/blob/main/README.md
  name: end-user-token
  type: custom
slug: datashare-authentication
source_filename: datashare-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://github.com/datashare-public/sasspay-demo/blob/main/src/pages/api/end_user_token/%5Bend_user%5D/index.ts\nschemes:\n- name: end-user-token\n  type: custom\n  description: A backend handler mints a per-end-user token by calling createEndUserToken() from @datashare/react with a customer privateKey (DATASHARE_PRIVATE_KEY) and organizationId (DATASHARE_ORGANIZATION_ID), then returns { endUserToken } to the frontend DataShareProvider.\n  credentials:\n  - DATASHARE_PRIVATE_KEY\n  - DATASHARE_ORGANIZATION_ID\n  evidence: https://github.com/datashare-public/sasspay-demo/blob/main/README.md\nnote: Taken only from the public demo repo. No API host, HTTP auth scheme or OpenAPI securityScheme is published, and the docs host (docs.datashare.co) did not resolve on 2026-12-15.\n"
source_yaml_url: https://artifacts.apis.io/datashare/authentication/datashare-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Embedded Analytics
- Dashboards
- Data Engineering
- Databases
- Business Intelligence
- Data Exports
---
