---
api_specs:
- filename: todesktop-openapi-generated.yml
  format: yaml
  label: ToDesktop API
  slug: todesktop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todesktop/openapi/_ae-authored/todesktop-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: todesktop.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  7 11:25:06 2027 GMT
  host: www.todesktop.com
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
name: ToDesktop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToDesktop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ToDesktop
provider_slug: todesktop
slug: todesktop-domain-security
source_filename: todesktop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.todesktop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:25:06 2027 GMT\n  hsts: false\ndomains:\n- domain: todesktop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/todesktop/security/todesktop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Desktop Applications
- Electron
- Build Automation
- Software Distribution
- Code Signing
- Auto Updates
- Developer Tools
---
