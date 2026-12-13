---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: finture.com
  spf: true
hosts:
- cert_expires: Feb 20 03:42:56 2027 GMT
  host: finture.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Finture Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finture, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Finture
provider_slug: finture
slug: finture-domain-security
source_filename: finture-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finture.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:42:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: finture.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finture/security/finture-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- IT Consulting
- Automation
- Process Optimization
- Financial Services
- Poland
---
