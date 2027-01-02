---
api_specs:
- filename: ideario-io-collections-api-openapi.yml
  format: yaml
  label: Ideario Collections API
  slug: ideario-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideario-io/openapi/ideario-io-collections-api-openapi.yml
- filename: ideario-io-ideas-api-openapi.yml
  format: yaml
  label: Ideario Ideas API
  slug: ideario-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideario-io/openapi/ideario-io-ideas-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ideario.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 02:17:03 2027 GMT
  host: ideario.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ideario Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ideario, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ideario
provider_slug: ideario-io
slug: ideario-io-domain-security
source_filename: ideario-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ideario.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 02:17:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ideario.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ideario-io/security/ideario-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ideas
- Productivity
- Writing
- Artificial Intelligence
- MCP
- Note Taking
- Planning
---
