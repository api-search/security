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
  domain: screenies.app
  spf: true
hosts:
- cert_expires: Jan  6 07:58:59 2027 GMT
  host: screenies.app
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Screenies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Screenies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Screenies
provider_slug: screenies-app
slug: screenies-app-domain-security
source_filename: screenies-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: screenies.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 07:58:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: screenies.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/screenies-app/security/screenies-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Screenshot Generator
- App Marketing
- Design
- Software-as-a-Service
---
