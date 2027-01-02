---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "entrust.net"
  - 0 issue "letsencrypt.org"
  - 0 issue "d-trust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: toshl.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 21:37:23 2027 GMT
  host: toshl.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 21 21:37:23 2027 GMT
  host: developer.toshl.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 21 21:37:23 2027 GMT
  host: api.toshl.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Toshl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toshl, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Toshl
provider_slug: toshl
slug: toshl-domain-security
source_filename: toshl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toshl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 21 21:37:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.toshl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 21 21:37:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.toshl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 21 21:37:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: toshl.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"d-trust.net\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n \
  \ dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toshl/security/toshl-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Personal Finance
- Budgeting
- Expense Tracking
- Fintech
- Banking
- Consumer App
- Company
---
