---
api_specs:
- filename: bmw-connecteddrive-containers-api-openapi.yml
  format: yaml
  label: BMW ConnectedDrive Containers API
  slug: bmw-connecteddrive-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bmw-connecteddrive/openapi/bmw-connecteddrive-containers-api-openapi.yml
- filename: bmw-connecteddrive-vehicles-api-openapi.yml
  format: yaml
  label: BMW ConnectedDrive Vehicles API
  slug: bmw-connecteddrive-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bmw-connecteddrive/openapi/bmw-connecteddrive-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bmwgroup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - openai
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bmw.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Feb 21 04:41:22 2027 GMT
  host: www.bmwgroup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 04:14:20 2027 GMT
  host: www.bmw.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 10:10:05 2027 GMT
  host: bmw-cardata.bmwgroup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BMW ConnectedDrive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BMW ConnectedDrive, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BMW ConnectedDrive
provider_slug: bmw-connecteddrive
slug: bmw-connecteddrive-domain-security
source_filename: bmw-connecteddrive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bmwgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:41:22 2027 GMT\n  hsts: null\n- host: www.bmw.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:14:20 2027 GMT\n  hsts: null\n- host: bmw-cardata.bmwgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 10:10:05 2027 GMT\n  hsts: null\ndomains:\n- domain: bmwgroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: bmw.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bmw-connecteddrive/security/bmw-connecteddrive-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Connected Vehicles
- Telematics
- Vehicle Data
- Car Data
- Connected Drive
- Electric Vehicles
- Charging
- MQTT
- Streaming
- OAuth
- Device Code Flow
- GDPR
- Right To Repair
- Mobility
- Authentication
---
