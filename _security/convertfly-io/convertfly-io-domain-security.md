---
api_specs:
- filename: convertfly-io-api-keys-api-openapi.yml
  format: yaml
  label: ConvertFly API keys API
  slug: convertfly-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-api-keys-api-openapi.yml
- filename: convertfly-io-jobs-api-openapi.yml
  format: yaml
  label: ConvertFly Jobs API
  slug: convertfly-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-jobs-api-openapi.yml
- filename: convertfly-io-operations-api-openapi.yml
  format: yaml
  label: ConvertFly Operations API
  slug: convertfly-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-operations-api-openapi.yml
- filename: convertfly-io-tasks-api-openapi.yml
  format: yaml
  label: ConvertFly Tasks API
  slug: convertfly-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-tasks-api-openapi.yml
- filename: convertfly-io-webhooks-api-openapi.yml
  format: yaml
  label: ConvertFly Webhooks API
  slug: convertfly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: convertfly.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 18:54:56 2027 GMT
  host: convertfly.io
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
name: ConvertFly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ConvertFly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ConvertFly
provider_slug: convertfly-io
slug: convertfly-io-domain-security
source_filename: convertfly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: convertfly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:54:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: convertfly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/convertfly-io/security/convertfly-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- File Conversion
- Documents
- Image
- Video
- Audio
- PDF
- OCR
- Webhook
- MCP
- Switzerland
---
