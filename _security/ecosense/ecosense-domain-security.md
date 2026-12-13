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
  domain: saferforyourhome.com
  spf: true
hosts:
- cert_expires: Jan 31 17:38:34 2027 GMT
  host: www.saferforyourhome.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EcoSense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EcoSense, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EcoSense
provider_slug: ecosense
slug: ecosense-domain-security
source_filename: ecosense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.saferforyourhome.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:38:34 2027 GMT\n  hsts: false\ndomains:\n- domain: saferforyourhome.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecosense/security/ecosense-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Homes
- Wellness
- Sustainability
- Cleaning
- Air Quality
---
