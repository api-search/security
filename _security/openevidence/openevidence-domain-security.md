---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: openevidence.com
  spf: true
hosts:
- cert_expires: Feb  6 06:34:30 2027 GMT
  host: www.openevidence.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenEvidence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenEvidence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenEvidence
provider_slug: openevidence
slug: openevidence-domain-security
source_filename: openevidence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openevidence.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 06:34:30 2027 GMT\n  hsts: null\ndomains:\n- domain: openevidence.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openevidence/security/openevidence-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Clinical Decision Support
- Medical AI
- Generative AI
- Evidence-Based Medicine
- Search
- Voice
---
