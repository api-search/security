---
api_specs:
- filename: itron-device-templates-api-openapi.yml
  format: yaml
  label: Itron Device Templates API
  slug: itron-device-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itron/openapi/itron-device-templates-api-openapi.yml
- filename: itron-devices-api-openapi.yml
  format: yaml
  label: Itron Devices API
  slug: itron-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itron/openapi/itron-devices-api-openapi.yml
- filename: itron-observations-api-openapi.yml
  format: yaml
  label: Itron Observations API
  slug: itron-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itron/openapi/itron-observations-api-openapi.yml
- filename: itron-tokens-api-openapi.yml
  format: yaml
  label: Itron Tokens API
  slug: itron-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itron/openapi/itron-tokens-api-openapi.yml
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
  domain: itron.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - webex
hosts:
- cert_expires: Mar 20 14:55:47 2027 GMT
  host: www.itron.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 20 14:55:47 2027 GMT
  host: na.itron.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 20 14:55:47 2027 GMT
  host: partner.itron.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Itron Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Itron, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Itron
provider_slug: itron
slug: itron-domain-security
source_filename: itron-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.itron.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 14:55:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: na.itron.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 14:55:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partner.itron.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 14:55:47 2027 GMT\n  hsts: null\ndomains:\n- domain: itron.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/itron/security/itron-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Itron
- Utilities
- Smart Meter
- Smart Grid
- Smart Cities
- IoT
- Energy
- Water
- Gas
- Electricity
- Distributed Intelligence
- Grid Edge
- AMI
- AMR
- RF Mesh
- IPv6
- OData
- Industrial IoT
- Fortune 1000
- NASDAQ ITRI
---
