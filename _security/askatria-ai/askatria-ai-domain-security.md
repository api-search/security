---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: askatria.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 20:02:51 2027 GMT
  host: askatria.ai
  hsts: null
  https: true
  https_record:
    alias: true
    ech: false
    present: true
    priority: 0
    target: askatria.ai.
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Atria Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atria, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Atria
provider_slug: askatria-ai
slug: askatria-ai-domain-security
source_filename: askatria-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: askatria.ai\n  https_record:\n    present: true\n    priority: 0\n    target: askatria.ai.\n    ech: false\n    alias: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:02:51 2027 GMT\n  hsts: null\ndomains:\n- domain: askatria.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askatria-ai/security/askatria-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Land-Intelligence
- Site Selection
- Zoning
---
