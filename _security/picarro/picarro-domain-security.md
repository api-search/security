---
api_specs:
- filename: picarro-sam-foup-asyncapi.yml
  format: yaml
  label: Picarro Edge — SAM FOUP gRPC API
  slug: picarro-edge-sam-foup-grpc-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/picarro/asyncapi/picarro-sam-foup-asyncapi.yml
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
  domain: picarro.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Feb 15 01:26:43 2027 GMT
  host: www.picarro.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: pcubed.picarro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 20 23:59:59 2027 GMT
  host: identity-prod.picarro.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Picarro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Picarro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Picarro
provider_slug: picarro
slug: picarro-domain-security
source_filename: picarro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.picarro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:26:43 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: pcubed.picarro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\n- host: identity-prod.picarro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: picarro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n \
  \   published: false\n"
source_yaml_url: https://artifacts.apis.io/picarro/security/picarro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gas Detection
- Environmental Monitoring
- Emissions
- Methane
- Greenhouse Gas
- Scientific Instruments
- Semiconductors
- Industrial IoT
- Sensors
- Analytics
- gRPC
---
