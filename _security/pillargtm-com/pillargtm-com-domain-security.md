---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pillargtm.com
  spf: false
hosts:
- cert_expires: Feb  5 07:17:18 2027 GMT
  host: pillargtm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pillar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pillar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Pillar
provider_slug: pillargtm-com
slug: pillargtm-com-domain-security
source_filename: pillargtm-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pillargtm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pillargtm.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pillargtm-com/security/pillargtm-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Revenue Architecture
- EdTech
- Public Sector
- B2B SaaS
- AI-native
---
