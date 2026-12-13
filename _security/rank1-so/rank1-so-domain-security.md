---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: rank1.so
  spf: true
hosts:
- cert_expires: Jan 31 11:47:29 2027 GMT
  host: rank1.so
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: rank1 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for rank1, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: rank1
provider_slug: rank1-so
slug: rank1-so-domain-security
source_filename: rank1-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rank1.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 11:47:29 2027 GMT\n  hsts: false\ndomains:\n- domain: rank1.so\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rank1-so/security/rank1-so-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- Marketing
---
