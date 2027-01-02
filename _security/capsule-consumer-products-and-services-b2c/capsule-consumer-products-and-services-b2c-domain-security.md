---
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: capsule.com
  spf: true
hosts:
- cert_expires: Jan 20 14:24:43 2027 GMT
  host: capsule.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Capsule Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capsule, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Capsule
provider_slug: capsule-consumer-products-and-services-b2c
slug: capsule-consumer-products-and-services-b2c-domain-security
source_filename: capsule-consumer-products-and-services-b2c-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capsule.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:24:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: capsule.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capsule-consumer-products-and-services-b2c/security/capsule-consumer-products-and-services-b2c-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pharmacy
- Healthcare
- Prescription Delivery
- Telehealth
- Consumer Services
---
