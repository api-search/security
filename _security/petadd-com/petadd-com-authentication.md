---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: PETADD Authentication
name_suffix: Authentication
oauth_flows: []
overview: PETADD declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PETADD
provider_slug: petadd-com
scheme_count: 1
schemes:
- applies_to:
  - https://www.petadd.com/feeds/products.json
  - https://www.petadd.com/feeds/suppliers.json
  evidence: '`/feeds/suppliers.json` and `/feeds/products.json`: the approved suppliers and the products on sale as two JSON files, rebuilt at most once an hour, no sign-in needed.'
  type: none
slug: petadd-com-authentication
source_filename: petadd-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.petadd.com/llms-full.txt\n- https://www.petadd.com/feeds/products.json\ndocs: https://www.petadd.com/llms-full.txt\nsummary: The only documented machine-readable surface is two static JSON feeds, and they need no credentials. llms-full.txt says they come with \"no sign-in needed\", and both returned 200 to plain unauthenticated GETs on 2026-12-24. Account areas (/app, /supplier, /admin, /api) need a login and the docs say they are closed to robots. No API key, OAuth or token scheme is documented for outside developers, and the account and login endpoints were not probed.\nschemes:\n- type: none\n  applies_to:\n  - https://www.petadd.com/feeds/products.json\n  - https://www.petadd.com/feeds/suppliers.json\n  evidence: '`/feeds/suppliers.json` and `/feeds/products.json`: the approved suppliers and the products on sale as two JSON files, rebuilt at most once an hour, no sign-in needed.'\n"
source_yaml_url: https://artifacts.apis.io/petadd-com/authentication/petadd-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketplace
- Wholesale
- B2B
- Pet Supplies
- Retail
- E-Commerce
- JSON Feeds
---
