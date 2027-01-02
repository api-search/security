---
api_specs:
- filename: farm-machinery-and-equipment-api-farm-machinery-api-openapi.yml
  format: yaml
  label: Farm Machinery and Equipment API Farm Machinery API
  slug: farm-machinery-and-equipment-api-farm-machinery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farm-machinery-and-equipment-api/openapi/farm-machinery-and-equipment-api-farm-machinery-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apifarmer.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 03:31:57 2027 GMT
  host: apifarmer.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.apifarmer.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Farm Machinery and Equipment API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farm Machinery and Equipment API, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Farm Machinery and Equipment API
provider_slug: farm-machinery-and-equipment-api
slug: farm-machinery-and-equipment-api-domain-security
source_filename: farm-machinery-and-equipment-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apifarmer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:31:57 2027 GMT\n  hsts: false\n- host: api.apifarmer.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: apifarmer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farm-machinery-and-equipment-api/security/farm-machinery-and-equipment-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Equipment
- Farms
- Machinery
---
