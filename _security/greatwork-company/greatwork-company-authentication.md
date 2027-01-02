---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Great Basics (Great Work) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Great Basics (Great Work) declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Great Basics (Great Work)
provider_slug: greatwork-company
scheme_count: 1
schemes:
- evidence: The Authorization header must reach WordPress.
  header: Authorization
  how_to_obtain: Create a REST API key in WooCommerce > Settings > Advanced > REST API, then copy the consumer key (ck_…) and consumer secret (cs_…) and paste them into Basketwell's settings in Zendesk.
  location: header
  name: WooCommerce Consumer Key/Secret
  type: http-basic
slug: greatwork-company-authentication
source_filename: greatwork-company-authentication.yml
source_heading: Authentication Profile
source_url: https://greatwork.company/apps/basketwell-for-woocommerce/guides/woocommerce-rest-api-key-for-zendesk
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://greatwork.company/apps/basketwell-for-woocommerce/guides/woocommerce-rest-api-key-for-zendesk\nsources:\n- https://greatwork.company/apps/basketwell-for-woocommerce/guides/woocommerce-rest-api-key-for-zendesk\n- https://greatwork.company/apps/creelwell-for-shopware/guides/create-shopware-integration-for-zendesk\n- https://greatwork.company/apps/lessonwell/guides/thinkific-api-key-for-zendesk\n- https://greatwork.company/apps/loyalwell/guides/connect-loyaltylion-yotpo-smile-to-zendesk\nschemes:\n- type: http-basic\n  name: WooCommerce Consumer Key/Secret\n  evidence: The Authorization header must reach WordPress.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a REST API key in WooCommerce > Settings > Advanced > REST API, then copy the consumer key (ck_…) and consumer secret\n    (cs_…) and paste them into Basketwell's settings in Zendesk.\ndocs: https://greatwork.company/apps/basketwell-for-woocommerce/guides/woocommerce-rest-api-key-for-zendesk\n"
source_yaml_url: https://artifacts.apis.io/greatwork-company/authentication/greatwork-company-authentication.yml
summary_line: 1 scheme
tags:
- Company
- File Tools
- Web App
- Credit Model
- Integration
---
