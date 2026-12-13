---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: upfit.mobile
  spf: true
hosts:
- cert_expires: Jan 19 10:57:49 2027 GMT
  host: www.upfit.mobile
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UpFit, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UpFit, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: UpFit, Inc.
provider_slug: upfit-mobile
slug: upfit-mobile-domain-security
source_filename: upfit-mobile-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upfit.mobile\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:57:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: upfit.mobile\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upfit-mobile/security/upfit-mobile-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Fitness
- Artificial Intelligence
- Mobile App
- Health
- iOS
---
