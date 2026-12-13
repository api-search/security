---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: speculus.co
  spf: true
hosts:
- cert_expires: Mar  4 22:51:24 2027 GMT
  host: speculus.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Speculus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speculus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Speculus
provider_slug: speculus
slug: speculus-domain-security
source_filename: speculus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speculus.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:51:24 2027 GMT\n  hsts: false\ndomains:\n- domain: speculus.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speculus/security/speculus-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- IP Enrichment
- Threat Intelligence
- Security
- Real-Time
---
