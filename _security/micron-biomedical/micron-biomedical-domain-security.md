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
  domain: micronbiomedical.com
  spf: true
hosts:
- cert_expires: Jan 28 12:01:40 2027 GMT
  host: www.micronbiomedical.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Micron Biomedical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Micron Biomedical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Micron Biomedical
provider_slug: micron-biomedical
slug: micron-biomedical-domain-security
source_filename: micron-biomedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.micronbiomedical.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:01:40 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: micronbiomedical.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/micron-biomedical/security/micron-biomedical-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biomedical
- Therapeutics
- Needle-free
- Vaccines
---
