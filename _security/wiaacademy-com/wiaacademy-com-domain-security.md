---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wiaacademy.com
  spf: true
hosts:
- cert_expires: Feb 14 02:36:49 2027 GMT
  host: wiaacademy.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WIA Academy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WIA Academy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WIA Academy
provider_slug: wiaacademy-com
slug: wiaacademy-com-domain-security
source_filename: wiaacademy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wiaacademy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:36:49 2027 GMT\n  hsts: false\ndomains:\n- domain: wiaacademy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiaacademy-com/security/wiaacademy-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Certification
- Blockchain
- Artificial Intelligence
- Metaverse
- Quantum Computing
- ESG
---
