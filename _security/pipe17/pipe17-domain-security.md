---
api_specs:
- filename: pipe17-openapi-generated.yml
  format: yaml
  label: Pipe17 API
  slug: pipe17-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipe17/openapi/_ae-authored/pipe17-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pipe17.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 29 02:11:42 2027 GMT
  host: pipe17.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pipe17 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipe17, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pipe17
provider_slug: pipe17
slug: pipe17-domain-security
source_filename: pipe17-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipe17.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:11:42 2027 GMT\n  hsts: false\ndomains:\n- domain: pipe17.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipe17/security/pipe17-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Order Management
- Inventory Visibility
- 3PL
- Enterprise Brands
- Connectors
- Artificial Intelligence
- Distributed Order Management
---
