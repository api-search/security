---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: socialswarm.si
  spf: false
hosts:
- cert_expires: Jan 15 02:12:50 2027 GMT
  host: socialswarm.si
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SocialSwarm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SocialSwarm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SocialSwarm
provider_slug: socialswarm-si
slug: socialswarm-si-domain-security
source_filename: socialswarm-si-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialswarm.si\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 02:12:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: socialswarm.si\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialswarm-si/security/socialswarm-si-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Open Source
- Collaboration
- Research
- Community
---
