---
api_specs:
- filename: onomondo-connectors-api-openapi.yml
  format: yaml
  label: Onomondo Connectors API
  slug: onomondo-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomondo/openapi/onomondo-connectors-api-openapi.yml
- filename: onomondo-network-lists-api-openapi.yml
  format: yaml
  label: Onomondo Network Lists API
  slug: onomondo-network-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomondo/openapi/onomondo-network-lists-api-openapi.yml
- filename: onomondo-sms-api-openapi.yml
  format: yaml
  label: Onomondo SMS API
  slug: onomondo-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomondo/openapi/onomondo-sms-api-openapi.yml
- filename: onomondo-tags-api-openapi.yml
  format: yaml
  label: Onomondo Tags API
  slug: onomondo-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomondo/openapi/onomondo-tags-api-openapi.yml
- filename: onomondo-usage-api-openapi.yml
  format: yaml
  label: Onomondo Usage API
  slug: onomondo-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomondo/openapi/onomondo-usage-api-openapi.yml
- filename: onomondo-webhooks-api-openapi.yml
  format: yaml
  label: Onomondo Webhooks API
  slug: onomondo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomondo/openapi/onomondo-webhooks-api-openapi.yml
- filename: onomondo-sims-api-openapi.yml
  format: yaml
  label: Onomondo SI Ms API
  slug: onomondo-sims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomondo/openapi/onomondo-sims-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onomondo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jun 15 13:50:34 2027 GMT
  host: onomondo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 09:00:47 2027 GMT
  host: docs.onomondo.com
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
- cert_expires: May  9 23:59:59 2027 GMT
  host: api.onomondo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Onomondo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Onomondo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Onomondo
provider_slug: onomondo
slug: onomondo-domain-security
source_filename: onomondo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onomondo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 13:50:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.onomondo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:00:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.onomondo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: onomondo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onomondo/security/onomondo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Connectivity
- Cellular
- SIM
- Telecommunications
---
