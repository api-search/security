---
api_specs:
- filename: ignoredby-ai-openapi-generated.yml
  format: yaml
  label: Ignored by AI (Felicior) API
  slug: ignoredby-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoredby-ai/openapi/_ae-authored/ignoredby-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ignoredby.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 06:21:04 2027 GMT
  host: ignoredby.ai
  hsts: false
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
name: Ignored by AI (Felicior) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ignored by AI (Felicior), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ignored by AI (Felicior)
provider_slug: ignoredby-ai
slug: ignoredby-ai-domain-security
source_filename: ignoredby-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ignoredby.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:21:04 2027 GMT\n  hsts: false\ndomains:\n- domain: ignoredby.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ignoredby-ai/security/ignoredby-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI visibility check
- Implementation services
- Custom AI app
- Local Business
---
