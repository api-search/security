---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: playbeat.digital
  spf: true
hosts:
- cert_expires: Feb 18 01:23:00 2027 GMT
  host: www.playbeat.digital
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Playbeat Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Playbeat Digital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Playbeat Digital
provider_slug: playbeat-digital
slug: playbeat-digital-domain-security
source_filename: playbeat-digital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.playbeat.digital\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:23:00 2027 GMT\n  hsts: false\ndomains:\n- domain: playbeat.digital\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playbeat-digital/security/playbeat-digital-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Digital Keys
- Gaming
- Payments
- E-Commerce
---
