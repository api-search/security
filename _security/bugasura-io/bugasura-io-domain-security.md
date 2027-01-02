---
api_specs:
- filename: bugasura-io-openapi-generated.yml
  format: yaml
  label: Bugasura API
  slug: bugasura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugasura-io/openapi/_ae-authored/bugasura-io-openapi-generated.yml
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
  domain: bugasura.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - facebook
  - google
hosts:
- cert_expires: Feb 27 18:23:01 2027 GMT
  host: bugasura.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bugasura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bugasura, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bugasura
provider_slug: bugasura-io
slug: bugasura-io-domain-security
source_filename: bugasura-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bugasura.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 18:23:01 2027 GMT\n  hsts: false\ndomains:\n- domain: bugasura.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bugasura-io/security/bugasura-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Bug Tracking
- Test Management
- Quality Assurance
- Software Testing
- AI Agents
- MCP
- Requirements Management
- Company
---
