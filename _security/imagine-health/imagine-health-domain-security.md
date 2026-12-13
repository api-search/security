---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: imaginehealth.com
  spf: true
hosts:
- cert_expires: Jan 10 18:51:20 2027 GMT
  host: www.imaginehealth.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Imagine Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imagine Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Imagine Health
provider_slug: imagine-health
slug: imagine-health-domain-security
source_filename: imagine-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.imaginehealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 18:51:20 2027 GMT\n  hsts: false\ndomains:\n- domain: imaginehealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imagine-health/security/imagine-health-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Benefits
- Employer
- Insurance
- Platform
- Savings
---
