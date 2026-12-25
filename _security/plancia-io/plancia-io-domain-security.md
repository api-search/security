---
api_specs:
- filename: plancia-io-account-api-openapi.yml
  format: yaml
  label: Plancia Account API
  slug: plancia-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-account-api-openapi.yml
- filename: plancia-io-clips-api-openapi.yml
  format: yaml
  label: Plancia Clips API
  slug: plancia-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-clips-api-openapi.yml
- filename: plancia-io-jobs-api-openapi.yml
  format: yaml
  label: Plancia Jobs API
  slug: plancia-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-jobs-api-openapi.yml
- filename: plancia-io-public-api-openapi.yml
  format: yaml
  label: Plancia Public API
  slug: plancia-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-public-api-openapi.yml
- filename: plancia-io-translation-api-openapi.yml
  format: yaml
  label: Plancia Translation API
  slug: plancia-io-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-translation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plancia.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 13:05:24 2027 GMT
  host: plancia.io
  hsts: false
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
name: Plancia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plancia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Plancia
provider_slug: plancia-io
slug: plancia-io-domain-security
source_filename: plancia-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plancia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 13:05:24 2027 GMT\n  hsts: false\ndomains:\n- domain: plancia.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plancia-io/security/plancia-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Video
- Video Generation
- Video Translation
- Lip Sync
- Dubbing
- Text to Video
- MCP
- Pay As You Go
---
