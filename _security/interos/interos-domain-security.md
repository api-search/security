---
api_specs:
- filename: interos-groups-api-openapi.yml
  format: yaml
  label: Interos Groups API
  slug: interos-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-groups-api-openapi.yml
- filename: interos-health-api-openapi.yml
  format: yaml
  label: Interos Health API
  slug: interos-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-health-api-openapi.yml
- filename: interos-organizations-api-openapi.yml
  format: yaml
  label: Interos Organizations API
  slug: interos-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-organizations-api-openapi.yml
- filename: interos-relationships-api-openapi.yml
  format: yaml
  label: Interos Relationships API
  slug: interos-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-relationships-api-openapi.yml
- filename: interos-watchtower-api-openapi.yml
  format: yaml
  label: Interos Watchtower API
  slug: interos-watchtower-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-watchtower-api-openapi.yml
- filename: interos-my-data-api-openapi.yml
  format: yaml
  label: Interos My Data API
  slug: interos-my-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interos/openapi/interos-my-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: interos.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Feb  2 19:02:30 2027 GMT
  host: www.interos.ai
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: api.interos.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Interos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interos, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Interos
provider_slug: interos
slug: interos-domain-security
source_filename: interos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.interos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:02:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.interos.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: interos.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interos/security/interos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Enterprise
- Supply Chain
- Risk Management
- Supplier Risk
- Third-Party Risk Management
- Artificial Intelligence
---
