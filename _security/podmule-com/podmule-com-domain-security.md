---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: podmule.com
  spf: false
hosts:
- cert_expires: Feb  9 11:38:21 2027 GMT
  host: podmule.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PodMule Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PodMule, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: PodMule
provider_slug: podmule-com
slug: podmule-com-domain-security
source_filename: podmule-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: podmule.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:38:21 2027 GMT\n  hsts: false\ndomains:\n- domain: podmule.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/podmule-com/security/podmule-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Podcasts
- Publishing
- Audio
- Automation
- Platform
---
