---
description: ''
domains:
- caa:
  - 0 issue "entrust.net"
  - 0 issue "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: health.gov
  spf: true
hosts:
- cert_expires: Jun  5 00:13:07 2027 GMT
  host: odphp.health.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyHealthfinder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyHealthfinder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MyHealthfinder
provider_slug: healthfinder
slug: healthfinder-domain-security
source_filename: healthfinder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: odphp.health.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 00:13:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: health.gov\n  dnssec: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"identrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthfinder/security/healthfinder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Government
- Public Health
- Preventive-Services
---
