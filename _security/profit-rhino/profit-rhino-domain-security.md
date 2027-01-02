---
api_specs:
- filename: profit-rhino-auth-api-openapi.yml
  format: yaml
  label: Profit Rhino Auth API
  slug: profit-rhino-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-auth-api-openapi.yml
- filename: profit-rhino-businessinformation-api-openapi.yml
  format: yaml
  label: Profit Rhino Business Information API
  slug: profit-rhino-businessinformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-businessinformation-api-openapi.yml
- filename: profit-rhino-manufacturer-api-openapi.yml
  format: yaml
  label: Profit Rhino Manufacturer API
  slug: profit-rhino-manufacturer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-manufacturer-api-openapi.yml
- filename: profit-rhino-optionboard-api-openapi.yml
  format: yaml
  label: Profit Rhino Option Board API
  slug: profit-rhino-optionboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-optionboard-api-openapi.yml
- filename: profit-rhino-partcategory-api-openapi.yml
  format: yaml
  label: Profit Rhino Part Category API
  slug: profit-rhino-partcategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-partcategory-api-openapi.yml
- filename: profit-rhino-parts-api-openapi.yml
  format: yaml
  label: Profit Rhino Parts API
  slug: profit-rhino-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-parts-api-openapi.yml
- filename: profit-rhino-partsmarkup-api-openapi.yml
  format: yaml
  label: Profit Rhino Parts Markup API
  slug: profit-rhino-partsmarkup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-partsmarkup-api-openapi.yml
- filename: profit-rhino-taskcategory-api-openapi.yml
  format: yaml
  label: Profit Rhino Task Category API
  slug: profit-rhino-taskcategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-taskcategory-api-openapi.yml
- filename: profit-rhino-tasks-api-openapi.yml
  format: yaml
  label: Profit Rhino Tasks API
  slug: profit-rhino-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-tasks-api-openapi.yml
- filename: profit-rhino-vendors-api-openapi.yml
  format: yaml
  label: Profit Rhino Vendors API
  slug: profit-rhino-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profit-rhino/openapi/profit-rhino-vendors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: profitrhino.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - openai
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: profitrhino.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 02:22:11 2027 GMT
  host: docs.profitrhino.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 21 00:17:31 2027 GMT
  host: secure.profitrhino.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Profit Rhino Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Profit Rhino, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Profit Rhino
provider_slug: profit-rhino
slug: profit-rhino-domain-security
source_filename: profit-rhino-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: profitrhino.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: false\n- host: docs.profitrhino.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:22:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: secure.profitrhino.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 21 00:17:31 2027 GMT\n  hsts: null\ndomains:\n- domain: profitrhino.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/profit-rhino/security/profit-rhino-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Flat-rate
- Contractor
- HVAC
- Software
- Sales Tool
---
