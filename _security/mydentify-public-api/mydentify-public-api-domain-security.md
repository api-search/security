---
api_specs:
- filename: mydentify-public-api-directories-api-openapi.yml
  format: yaml
  label: Mydentify Public API Directories API
  slug: mydentify-public-api-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydentify-public-api/openapi/mydentify-public-api-directories-api-openapi.yml
- filename: mydentify-public-api-directories-json-api-openapi.yml
  format: yaml
  label: Mydentify Public API Directories.json API
  slug: mydentify-public-api-directories-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydentify-public-api/openapi/mydentify-public-api-directories-json-api-openapi.yml
- filename: mydentify-public-api-imports-api-openapi.yml
  format: yaml
  label: Mydentify Public API Imports API
  slug: mydentify-public-api-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydentify-public-api/openapi/mydentify-public-api-imports-api-openapi.yml
- filename: mydentify-public-api-leaderboards-api-openapi.yml
  format: yaml
  label: Mydentify Public API Leaderboards API
  slug: mydentify-public-api-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydentify-public-api/openapi/mydentify-public-api-leaderboards-api-openapi.yml
- filename: mydentify-public-api-leaderboards-json-api-openapi.yml
  format: yaml
  label: Mydentify Public API Leaderboards.json API
  slug: mydentify-public-api-leaderboards-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydentify-public-api/openapi/mydentify-public-api-leaderboards-json-api-openapi.yml
- filename: mydentify-public-api-product-categories-json-api-openapi.yml
  format: yaml
  label: Mydentify Public API Product Categories.json API
  slug: mydentify-public-api-product-categories-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydentify-public-api/openapi/mydentify-public-api-product-categories-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: mydentify.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: mydentify.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 04:13:55 2027 GMT
  host: mydentify.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mydentify Public API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mydentify Public API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Mydentify Public API
provider_slug: mydentify-public-api
slug: mydentify-public-api-domain-security
source_filename: mydentify-public-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mydentify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:13:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mydentify.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mydentify.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mydentify-public-api/security/mydentify-public-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Product Discovery
- Startup Directories
- Leaderboards
- Research
- Software-as-a-Service
- Developer Tools
- Agent-Native
- llms.txt
- Agent Skills
- Directories
---
