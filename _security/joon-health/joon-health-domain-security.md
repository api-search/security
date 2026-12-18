---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: joonhealth.co
  spf: true
hosts:
- cert_expires: Feb 11 05:51:06 2027 GMT
  host: joonhealth.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Joon Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Joon Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Joon Health
provider_slug: joon-health
slug: joon-health-domain-security
source_filename: joon-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joonhealth.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:51:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: joonhealth.co\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joon-health/security/joon-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Behavioral Health
- Pediatrics
- ABA Therapy
- Parent Training
- HIPAA
---
