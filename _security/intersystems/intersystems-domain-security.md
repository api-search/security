---
api_specs:
- filename: intersystems-group-api-openapi.yml
  format: yaml
  label: InterSystems Group API
  slug: intersystems-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intersystems/openapi/intersystems-group-api-openapi.yml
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
  domain: intersystems.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - miro
  - openai
  - webex
hosts:
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: www.intersystems.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 09:40:42 2027 GMT
  host: developer.intersystems.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: InterSystems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InterSystems, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: InterSystems
provider_slug: intersystems
slug: intersystems-domain-security
source_filename: intersystems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.intersystems.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\n- host: developer.intersystems.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 09:40:42 2027 GMT\n  hsts: null\ndomains:\n- domain: intersystems.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - miro\n  - openai\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intersystems/security/intersystems-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
