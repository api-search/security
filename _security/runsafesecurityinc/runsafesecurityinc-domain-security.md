---
api_specs:
- filename: runsafesecurityinc-openapi-generated.yml
  format: yaml
  label: RunSafe Security API
  slug: runsafesecurityinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsafesecurityinc/openapi/_ae-authored/runsafesecurityinc-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: runsafesecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 26 12:35:07 2027 GMT
  host: runsafesecurity.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RunSafe Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RunSafe Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RunSafe Security
provider_slug: runsafesecurityinc
slug: runsafesecurityinc-domain-security
source_filename: runsafesecurityinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runsafesecurity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:35:07 2027 GMT\n  hsts: false\ndomains:\n- domain: runsafesecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runsafesecurityinc/security/runsafesecurityinc-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Security
- Embedded
- SBOM
- Compliance
---
