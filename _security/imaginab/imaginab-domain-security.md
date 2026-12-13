---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: imaginab.com
  spf: true
hosts:
- cert_expires: Jan 13 10:11:38 2027 GMT
  host: imaginab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ImaginAb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ImaginAb, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ImaginAb
provider_slug: imaginab
slug: imaginab-domain-security
source_filename: imaginab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imaginab.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 10:11:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: imaginab.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imaginab/security/imaginab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- Imaging
- Oncology
- CD8
- Pets
---
