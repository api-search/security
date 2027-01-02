---
description: ''
domains:
- bimi: false
  caa:
  - cdn.webflow.com.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: reeldata.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 08:10:10 2027 GMT
  host: reeldata.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: ReelData AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReelData AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: ReelData AI
provider_slug: reeldata-ai
slug: reeldata-ai-domain-security
source_filename: reeldata-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reeldata.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:10:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reeldata.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cdn.webflow.com.\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reeldata-ai/security/reeldata-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Aquaculture
- Artificial Intelligence
- Computer Vision
- Agriculture
- Sustainability
- Food Production
---
