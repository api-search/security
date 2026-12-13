---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: sciencetostartup.com
  spf: false
hosts:
- cert_expires: Jan 18 19:20:28 2027 GMT
  host: sciencetostartup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ScienceToStartup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScienceToStartup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: ScienceToStartup
provider_slug: sciencetostartup-com
slug: sciencetostartup-com-domain-security
source_filename: sciencetostartup-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sciencetostartup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:20:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sciencetostartup.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sciencetostartup-com/security/sciencetostartup-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data
- Training
- Research
- Marketplace
- Platform
---
