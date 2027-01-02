---
api_specs:
- filename: airbyte-airbyte-marketing-site-api-openapi.yml
  format: yaml
  label: Airbyte Airbyte Marketing Site API
  slug: airbyte-airbyte-marketing-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbyte/openapi/airbyte-airbyte-marketing-site-api-openapi.yml
- filename: airbyte-well-known-api-openapi.yml
  format: yaml
  label: Airbyte .well Known API
  slug: airbyte-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbyte/openapi/airbyte-well-known-api-openapi.yml
- filename: airbyte-x402-api-openapi.yml
  format: yaml
  label: Airbyte X402 API
  slug: airbyte-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbyte/openapi/airbyte-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: airbyte.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 00:13:47 2027 GMT
  host: www.airbyte.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 00:13:47 2027 GMT
  host: airbyte.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 12:22:26 2027 GMT
  host: api.airbyte.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airbyte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airbyte, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Airbyte
provider_slug: airbyte
slug: airbyte-domain-security
source_filename: airbyte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airbyte.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: airbyte.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.airbyte.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:22:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: airbyte.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airbyte/security/airbyte-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Integration
- ETL
- ELT
- Open Source
- Data Pipeline
- Connectors
- Data
---
