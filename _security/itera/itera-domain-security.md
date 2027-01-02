---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.itera.co
    published: true
  dnssec: true
  domain: itera.co
  spf: true
hosts:
- cert_expires: Feb 10 10:54:56 2027 GMT
  host: www.itera.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Itera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Itera, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Itera
provider_slug: itera
slug: itera-domain-security
source_filename: itera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.itera.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:54:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: itera.co\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.itera.co\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/itera/security/itera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hardware prototyping
- Firmware development
- Circuit testing
- Remote validation
---
