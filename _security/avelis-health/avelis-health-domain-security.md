---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: avelishealth.com
  spf: true
hosts:
- cert_expires: Mar  9 16:03:28 2027 GMT
  host: avelishealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Avelian Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avelian Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Avelian Health
provider_slug: avelis-health
slug: avelis-health-domain-security
source_filename: avelis-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: avelishealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:03:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: avelishealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avelis-health/security/avelis-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Medical Claims
- Payment Integrity
- Artificial Intelligence
- Health Insurance
- Voice AI
- Y Combinator
---
