---
api_specs:
- filename: dxchange-openapi-generated.yml
  format: yaml
  label: DXchange.io API
  slug: dxchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxchange/openapi/_ae-authored/dxchange-openapi-generated.yml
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
  domain: axway.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: Jan 23 07:56:36 2027 GMT
  host: www.axway.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 07:33:13 2027 GMT
  host: docs.axway.com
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
name: DXchange.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DXchange.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DXchange.io
provider_slug: dxchange
slug: dxchange-domain-security
source_filename: dxchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.axway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:56:36 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.axway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:33:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: axway.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dxchange/security/dxchange-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Integration
- API Management
- Managed File Transfer
- B2B Integration
- Enterprise Data
---
