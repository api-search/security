---
api_specs:
- filename: finchnode-com-api-openapi.yml
  format: yaml
  label: FinchNode Developer API API
  slug: finchnode-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchnode-com/openapi/_original/finchnode-com-api-openapi.yml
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
  domain: finchnode.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 18:50:34 2027 GMT
  host: finchnode.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:55:09 2027 GMT
  host: api.finchnode.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: finchnode-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for finchnode-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: finchnode-com
provider_slug: finchnode-com
slug: finchnode-com-domain-security
source_filename: finchnode-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finchnode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:50:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.finchnode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:55:09 2027 GMT\n  hsts: null\ndomains:\n- domain: finchnode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finchnode-com/security/finchnode-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Electronic Health Records
- Open Data
---
