---
api_specs:
- filename: urban-outfitters-creatives-api-openapi.yml
  format: yaml
  label: Urban Outfitters Creatives API
  slug: urban-outfitters-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urban-outfitters/openapi/urban-outfitters-creatives-api-openapi.yml
- filename: urban-outfitters-inventory-api-openapi.yml
  format: yaml
  label: Urban Outfitters Inventory API
  slug: urban-outfitters-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urban-outfitters/openapi/urban-outfitters-inventory-api-openapi.yml
- filename: urban-outfitters-links-api-openapi.yml
  format: yaml
  label: Urban Outfitters Links API
  slug: urban-outfitters-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urban-outfitters/openapi/urban-outfitters-links-api-openapi.yml
- filename: urban-outfitters-orders-api-openapi.yml
  format: yaml
  label: Urban Outfitters Orders API
  slug: urban-outfitters-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urban-outfitters/openapi/urban-outfitters-orders-api-openapi.yml
- filename: urban-outfitters-products-api-openapi.yml
  format: yaml
  label: Urban Outfitters Products API
  slug: urban-outfitters-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urban-outfitters/openapi/urban-outfitters-products-api-openapi.yml
- filename: urban-outfitters-reports-api-openapi.yml
  format: yaml
  label: Urban Outfitters Reports API
  slug: urban-outfitters-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urban-outfitters/openapi/urban-outfitters-reports-api-openapi.yml
- filename: urban-outfitters-shipments-api-openapi.yml
  format: yaml
  label: Urban Outfitters Shipments API
  slug: urban-outfitters-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urban-outfitters/openapi/urban-outfitters-shipments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: urban-outfitters.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: urbanoutfitters.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- host: www.urban-outfitters.com
  https: false
  https_record:
    present: false
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.urbanoutfitters.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.rakutenadvertising.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Urban Outfitters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Urban Outfitters, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Urban Outfitters
provider_slug: urban-outfitters
slug: urban-outfitters-domain-security
source_filename: urban-outfitters-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.urban-outfitters.com\n  https_record:\n    present: false\n  https: false\n- host: www.urbanoutfitters.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\n- host: api.rakutenadvertising.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: urban-outfitters.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: urbanoutfitters.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urban-outfitters/security/urban-outfitters-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Retail
- Fashion
- Apparel
- E-Commerce
- Affiliates
- Marketplace
- Fortune 1000
---
