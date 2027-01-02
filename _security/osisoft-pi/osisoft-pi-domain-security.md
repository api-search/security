---
api_specs:
- filename: osisoft-pi-assetservers-api-openapi.yml
  format: yaml
  label: osisoft-pi AssetServers API
  slug: osisoft-pi-assetservers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-assetservers-api-openapi.yml
- filename: osisoft-pi-attributes-api-openapi.yml
  format: yaml
  label: osisoft-pi Attributes API
  slug: osisoft-pi-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-attributes-api-openapi.yml
- filename: osisoft-pi-dataservers-api-openapi.yml
  format: yaml
  label: osisoft-pi DataServers API
  slug: osisoft-pi-dataservers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-dataservers-api-openapi.yml
- filename: osisoft-pi-elements-api-openapi.yml
  format: yaml
  label: osisoft-pi Elements API
  slug: osisoft-pi-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-elements-api-openapi.yml
- filename: osisoft-pi-eventframes-api-openapi.yml
  format: yaml
  label: osisoft-pi EventFrames API
  slug: osisoft-pi-eventframes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-eventframes-api-openapi.yml
- filename: osisoft-pi-pipoints-api-openapi.yml
  format: yaml
  label: osisoft-pi PIPoints API
  slug: osisoft-pi-pipoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-pipoints-api-openapi.yml
- filename: osisoft-pi-streams-api-openapi.yml
  format: yaml
  label: osisoft-pi Streams API
  slug: osisoft-pi-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-streams-api-openapi.yml
- filename: osisoft-pi-batch-requests-api-openapi.yml
  format: yaml
  label: OSIsoft PI System Batch Requests API
  slug: osisoft-pi-batch-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osisoft-pi/openapi/osisoft-pi-batch-requests-api-openapi.yml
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
  domain: aveva.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Jan 25 15:26:07 2027 GMT
  host: docs.aveva.com
  hsts: true
  hsts_max_age: 15638400
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 07:11:58 2027 GMT
  host: www.aveva.com
  hsts: true
  hsts_max_age: 15638400
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.aveva.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OSIsoft PI System Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OSIsoft PI System, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OSIsoft PI System
provider_slug: osisoft-pi
slug: osisoft-pi-domain-security
source_filename: osisoft-pi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.aveva.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:26:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15638400\n- host: www.aveva.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:11:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15638400\n- host: api.aveva.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aveva.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n\
  \  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/osisoft-pi/security/osisoft-pi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Manufacturing
- Cloud
- IoT
- Time Series
---
