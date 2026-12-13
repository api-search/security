---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: edificehealth.com
  spf: true
hosts:
- cert_expires: Jan  6 18:27:31 2027 GMT
  host: edificehealth.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Edifice Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Edifice Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Edifice Health
provider_slug: edifice-health
slug: edifice-health-domain-security
source_filename: edifice-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edificehealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 18:27:31 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: edificehealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edifice-health/security/edifice-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Diagnostics
- Inflammation
- At-Home Testing
---
