---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: seurastreio.com.br
  spf: true
hosts:
- cert_expires: Dec 28 02:16:05 2026 GMT
  host: seurastreio.com.br
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Seu Rastreio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seu Rastreio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Seu Rastreio
provider_slug: seurastreio-com-br
slug: seurastreio-com-br-domain-security
source_filename: seurastreio-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seurastreio.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 02:16:05 2026 GMT\n  hsts: false\ndomains:\n- domain: seurastreio.com.br\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seurastreio-com-br/security/seurastreio-com-br-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Tracking
- E-Commerce
- Logistics
- Brazil
---
