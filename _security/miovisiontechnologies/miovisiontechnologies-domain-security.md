---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: miovision.com
  spf: true
hosts:
- cert_expires: Feb  8 20:57:40 2027 GMT
  host: miovision.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Miovision Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Miovision, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Miovision
provider_slug: miovisiontechnologies
slug: miovisiontechnologies-domain-security
source_filename: miovisiontechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: miovision.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:57:40 2027 GMT\n  hsts: false\ndomains:\n- domain: miovision.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/miovisiontechnologies/security/miovisiontechnologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Traffic Engineering
- Intelligent Transportation
- Priority Control
- V2X
- Connected Vehicles
- Traffic Optimization
- Data Collection
- Smart Cities
---
