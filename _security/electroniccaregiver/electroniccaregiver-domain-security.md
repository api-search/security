---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: electroniccaregiver.com
  spf: true
hosts:
- cert_expires: Feb  5 13:51:17 2027 GMT
  host: electroniccaregiver.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Electronic Caregiver Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Electronic Caregiver, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Electronic Caregiver
provider_slug: electroniccaregiver
slug: electroniccaregiver-domain-security
source_filename: electroniccaregiver-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: electroniccaregiver.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:51:17 2027 GMT\n  hsts: false\ndomains:\n- domain: electroniccaregiver.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/electroniccaregiver/security/electroniccaregiver-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Home Care
- Digital Health
- Care Platform
---
