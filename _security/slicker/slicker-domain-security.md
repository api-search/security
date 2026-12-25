---
api_specs:
- filename: slicker-ingestservice-api-openapi.yml
  format: yaml
  label: Slicker Ingest Service API
  slug: slicker-ingestservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-ingestservice-api-openapi.yml
- filename: slicker-pause-collection-api-openapi.yml
  format: yaml
  label: Slicker Pause Collection API
  slug: slicker-pause-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-pause-collection-api-openapi.yml
- filename: slicker-publicapiservice-api-openapi.yml
  format: yaml
  label: Slicker Public API Service API
  slug: slicker-publicapiservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-publicapiservice-api-openapi.yml
- filename: slicker-recovery-action-api-openapi.yml
  format: yaml
  label: Slicker Recovery Action API
  slug: slicker-recovery-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-recovery-action-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slickerhq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 20:44:44 2027 GMT
  host: www.slickerhq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Slicker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slicker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Slicker
provider_slug: slicker
slug: slicker-domain-security
source_filename: slicker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.slickerhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:44:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: slickerhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slicker/security/slicker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Failed Payment Recovery
- Dunning
- Payment Analytics
- Subscriptions
- Billing
- Artificial Intelligence
- MCP
---
