---
api_specs:
- filename: hubrise-openapi-generated.yml
  format: yaml
  label: HubRise API
  slug: hubrise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubrise/openapi/_ae-authored/hubrise-openapi-generated.yml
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
  domain: hubrise.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar  2 22:47:07 2027 GMT
  host: hubrise.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  2 22:47:07 2027 GMT
  host: www.hubrise.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  2 22:46:57 2027 GMT
  host: api.hubrise.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HubRise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HubRise, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HubRise
provider_slug: hubrise
slug: hubrise-domain-security
source_filename: hubrise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hubrise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  2 22:47:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: www.hubrise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  2 22:47:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.hubrise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  2 22:46:57 2027 GMT\n  hsts: null\ndomains:\n- domain: hubrise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hubrise/security/hubrise-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Integration
- Retail
- Hospitality
---
