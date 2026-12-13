---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: supersubject.ai
  spf: true
hosts:
- cert_expires: Feb 26 13:12:09 2027 GMT
  host: contivo-oracle.supersubject.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Contivo Oracle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contivo Oracle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Contivo Oracle
provider_slug: contivo-oracle
slug: contivo-oracle-domain-security
source_filename: contivo-oracle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contivo-oracle.supersubject.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:12:09 2027 GMT\n  hsts: null\ndomains:\n- domain: supersubject.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contivo-oracle/security/contivo-oracle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Divination
- iching
- Tarot
- Oracle
- Open Source
---
