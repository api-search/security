---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: buildops.com
  spf: true
hosts:
- cert_expires: Feb 19 14:47:36 2027 GMT
  host: buildops.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 01:04:16 2027 GMT
  host: developer.buildops.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: public-api.live.buildops.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BuildOps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuildOps, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BuildOps
provider_slug: buildops
slug: buildops-domain-security
source_filename: buildops-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildops.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:47:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.buildops.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:04:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.live.buildops.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: buildops.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildops/security/buildops-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Construction Software
- Field Service Management
- Contractor Management
- Commercial Services
- HVAC
- ERP Integration
- CRM
---
