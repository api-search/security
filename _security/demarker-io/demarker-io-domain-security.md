---
api_specs:
- filename: demarker-io-account-api-openapi.yml
  format: yaml
  label: Demarker Account API
  slug: demarker-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-account-api-openapi.yml
- filename: demarker-io-jobs-api-openapi.yml
  format: yaml
  label: Demarker Jobs API
  slug: demarker-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-jobs-api-openapi.yml
- filename: demarker-io-scan-api-openapi.yml
  format: yaml
  label: Demarker Scan API
  slug: demarker-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-scan-api-openapi.yml
- filename: demarker-io-upload-api-openapi.yml
  format: yaml
  label: Demarker Upload API
  slug: demarker-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-upload-api-openapi.yml
- filename: demarker-io-webhooks-api-openapi.yml
  format: yaml
  label: Demarker Webhooks API
  slug: demarker-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: demarker.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 15:47:47 2027 GMT
  host: demarker.io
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
name: Demarker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Demarker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Demarker
provider_slug: demarker-io
slug: demarker-io-domain-security
source_filename: demarker-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: demarker.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 15:47:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: demarker.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/demarker-io/security/demarker-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Image Processing
- Watermark Removal
- Metadata
- Content Provenance
- MCP
---
