---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: heydayhealth.com
  spf: true
hosts:
- cert_expires: Jan 23 19:18:00 2027 GMT
  host: www.heydayhealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Heyday Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heyday Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Heyday Health
provider_slug: heyday-health
slug: heyday-health-domain-security
source_filename: heyday-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heydayhealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:18:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: heydayhealth.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heyday-health/security/heyday-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Health
- Digital Health
- Telehealth
- Platform
---
