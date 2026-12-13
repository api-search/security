---
api_specs:
- filename: swisscom-process-create-api-openapi.yml
  format: yaml
  label: 'Swisscom Process: create API'
  slug: swisscom-process-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisscom/openapi/swisscom-process-create-api-openapi.yml
- filename: swisscom-process-read-api-openapi.yml
  format: yaml
  label: 'Swisscom Process: read API'
  slug: swisscom-process-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisscom/openapi/swisscom-process-read-api-openapi.yml
- filename: swisscom-signatures-api-openapi.yml
  format: yaml
  label: Swisscom Signatures API
  slug: swisscom-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisscom/openapi/swisscom-signatures-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: swisscom.ch
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: swisscom.com
  spf: true
hosts:
- cert_expires: Jan  6 09:04:36 2027 GMT
  host: www.swisscom.ch
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 15:02:52 2027 GMT
  host: digital.swisscom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 20 10:52:19 2027 GMT
  host: api.swisscom.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swisscom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swisscom, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Swisscom
provider_slug: swisscom
slug: swisscom-domain-security
source_filename: swisscom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swisscom.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 09:04:36 2027 GMT\n  hsts: null\n- host: digital.swisscom.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:02:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.swisscom.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 10:52:19 2027 GMT\n  hsts: null\ndomains:\n- domain: swisscom.ch\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: swisscom.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swisscom/security/swisscom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Switzerland
- Mobile Network Operator
- Broadband
- Network APIs
- Open Gateway
- Messaging
- SMS
- Voice
- Identity Verification
- Mobility Data
- Digital Signature
- eSIM
- Artificial Intelligence
---
