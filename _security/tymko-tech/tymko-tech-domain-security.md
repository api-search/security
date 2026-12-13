---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tymko.tech
  spf: true
hosts:
- cert_expires: Jan 13 06:07:59 2027 GMT
  host: tymko.tech
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tymko Tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tymko Tech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tymko Tech
provider_slug: tymko-tech
slug: tymko-tech-domain-security
source_filename: tymko-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tymko.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 06:07:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: tymko.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tymko-tech/security/tymko-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IT Consulting
- Cybersecurity
- Automation
- Infrastructure
- Audit
---
