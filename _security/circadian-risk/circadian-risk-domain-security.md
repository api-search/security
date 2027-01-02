---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: circadianrisk.com
  spf: true
hosts:
- cert_expires: Feb  4 20:06:55 2027 GMT
  host: www.circadianrisk.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Circadian Risk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Circadian Risk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Circadian Risk
provider_slug: circadian-risk
slug: circadian-risk-domain-security
source_filename: circadian-risk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.circadianrisk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:06:55 2027 GMT\n  hsts: false\ndomains:\n- domain: circadianrisk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/circadian-risk/security/circadian-risk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Security
- Physical Risk
- Platform
- Risk Management
---
