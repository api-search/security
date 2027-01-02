---
api_specs:
- filename: shruwd-io-brands-api-openapi.yml
  format: yaml
  label: Shruwd Brands API
  slug: shruwd-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-brands-api-openapi.yml
- filename: shruwd-io-connections-api-openapi.yml
  format: yaml
  label: Shruwd Connections API
  slug: shruwd-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-connections-api-openapi.yml
- filename: shruwd-io-discovery-api-openapi.yml
  format: yaml
  label: Shruwd Discovery API
  slug: shruwd-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-discovery-api-openapi.yml
- filename: shruwd-io-entities-api-openapi.yml
  format: yaml
  label: Shruwd Entities API
  slug: shruwd-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-entities-api-openapi.yml
- filename: shruwd-io-findings-api-openapi.yml
  format: yaml
  label: Shruwd Findings API
  slug: shruwd-io-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-findings-api-openapi.yml
- filename: shruwd-io-measurement-api-openapi.yml
  format: yaml
  label: Shruwd Measurement API
  slug: shruwd-io-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-measurement-api-openapi.yml
- filename: shruwd-io-prompts-api-openapi.yml
  format: yaml
  label: Shruwd Prompts API
  slug: shruwd-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-prompts-api-openapi.yml
- filename: shruwd-io-workspace-api-openapi.yml
  format: yaml
  label: Shruwd Workspace API
  slug: shruwd-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shruwd-io/openapi/shruwd-io-workspace-api-openapi.yml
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
  domain: shruwd.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb  5 12:59:11 2027 GMT
  host: shruwd.io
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
name: Shruwd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shruwd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shruwd
provider_slug: shruwd-io
slug: shruwd-io-domain-security
source_filename: shruwd-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shruwd.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 12:59:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shruwd.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shruwd-io/security/shruwd-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Search Visibility
- Marketing
- Analytics
- B2B
---
