---
api_specs:
- filename: leadbase-io-operations-api-openapi.yml
  format: yaml
  label: Leadbase Operations API
  slug: leadbase-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadbase-io/openapi/leadbase-io-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-25'
    index:
    - alpn:
      - h2
      - h3
      target: www.leadbase.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: leadbase.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 18:33:17 2027 GMT
  host: leadbase.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Leadbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leadbase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Leadbase
provider_slug: leadbase-io
slug: leadbase-io-domain-security
source_filename: leadbase-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leadbase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:33:17 2027 GMT\n  hsts: false\ndomains:\n- domain: leadbase.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: true\n    index:\n    - target: www.leadbase.io\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/leadbase-io/security/leadbase-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Lead Generation
- B2B Data
- Data Enrichment
- Sales Intelligence
- MCP
- AI Agents
- Prospecting
---
