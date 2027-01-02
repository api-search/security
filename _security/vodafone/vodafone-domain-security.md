---
api_specs:
- filename: vodafone-openapi-generated.yml
  format: yaml
  label: Vodafone API
  slug: vodafone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vodafone/openapi/_ae-authored/vodafone-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vodafone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - globalsign
  - google
  - stripe
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: www.vodafone.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 16:39:55 2027 GMT
  host: developer.vodafone.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vodafone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vodafone, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vodafone
provider_slug: vodafone
slug: vodafone-domain-security
source_filename: vodafone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vodafone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.vodafone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 16:39:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vodafone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - globalsign\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vodafone/security/vodafone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Mobile Network Operator
- 5G
- 4G
- Connectivity
- Broadband
- IoT
- Open Gateway
- CAMARA
- Network APIs
- Identity
- SIM Swap
- Number Verification
- Quality on Demand
- Quality of Service
- Roaming
- SMS
- Messaging
- Analytics
- Footfall
- Location
- Vodafone Business
- M-PESA
- Mobile Financial Services
- Enterprise
- Europe
- Africa
- United Kingdom
---
