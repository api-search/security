---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: nearhub.com
  spf: true
hosts:
- cert_expires: Feb  1 14:18:05 2027 GMT
  host: nearhub.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nearhub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nearhub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Nearhub
provider_slug: nearhub
slug: nearhub-domain-security
source_filename: nearhub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nearhub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:18:05 2027 GMT\n  hsts: false\ndomains:\n- domain: nearhub.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nearhub/security/nearhub-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Community
- Local Events
- Private Chat
---
