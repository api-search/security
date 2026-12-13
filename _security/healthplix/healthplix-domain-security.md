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
  domain: healthplix.com
  spf: true
hosts:
- cert_expires: Jan 11 15:58:43 2027 GMT
  host: www.healthplix.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HealthPlix Technologies Private Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HealthPlix Technologies Private Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HealthPlix Technologies Private Limited
provider_slug: healthplix
slug: healthplix-domain-security
source_filename: healthplix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.healthplix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 15:58:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: healthplix.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthplix/security/healthplix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Electronic Health Records
- Digital Health
---
