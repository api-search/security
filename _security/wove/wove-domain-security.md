---
api_specs:
- filename: wove-authentication-api-openapi.yml
  format: yaml
  label: Wove Authentication API
  slug: wove-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-authentication-api-openapi.yml
- filename: wove-documents-api-openapi.yml
  format: yaml
  label: Wove Documents API
  slug: wove-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-documents-api-openapi.yml
- filename: wove-query-bank-api-openapi.yml
  format: yaml
  label: Wove Query Bank API
  slug: wove-query-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-query-bank-api-openapi.yml
- filename: wove-rates-api-openapi.yml
  format: yaml
  label: Wove Rates API
  slug: wove-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-rates-api-openapi.yml
- filename: wove-shipments-api-openapi.yml
  format: yaml
  label: Wove Shipments API
  slug: wove-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-shipments-api-openapi.yml
- filename: wove-sources-api-openapi.yml
  format: yaml
  label: Wove Sources API
  slug: wove-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-sources-api-openapi.yml
- filename: wove-tariffs-api-openapi.yml
  format: yaml
  label: Wove Tariffs API
  slug: wove-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-tariffs-api-openapi.yml
- filename: wove-testing-api-openapi.yml
  format: yaml
  label: Wove Testing API
  slug: wove-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-testing-api-openapi.yml
- filename: wove-tms-organizations-api-openapi.yml
  format: yaml
  label: Wove TMS Organizations API
  slug: wove-tms-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-tms-organizations-api-openapi.yml
- filename: wove-webhooks-api-openapi.yml
  format: yaml
  label: Wove Webhooks API
  slug: wove-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wove/openapi/wove-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wove.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 13 05:38:00 2027 GMT
  host: wove.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 06:51:44 2027 GMT
  host: api.wove.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: staging-api.wove.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wove, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wove
provider_slug: wove
slug: wove-domain-security
source_filename: wove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 05:38:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.wove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 06:51:44 2027 GMT\n  hsts: null\n- host: staging-api.wove.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: wove.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wove/security/wove-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
