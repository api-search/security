---
api_specs:
- filename: healthrecordrights-com-cases-api-openapi.yml
  format: yaml
  label: Health Record Rights Cases API
  slug: healthrecordrights-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-cases-api-openapi.yml
- filename: healthrecordrights-com-countries-api-openapi.yml
  format: yaml
  label: Health Record Rights Countries API
  slug: healthrecordrights-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-countries-api-openapi.yml
- filename: healthrecordrights-com-health-record-rights-index-api-api-openapi.yml
  format: yaml
  label: Health Record Rights Health Record Rights Index API
  slug: healthrecordrights-com-health-record-rights-index-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-health-record-rights-index-api-api-openapi.yml
- filename: healthrecordrights-com-method-api-openapi.yml
  format: yaml
  label: Health Record Rights Method API
  slug: healthrecordrights-com-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-method-api-openapi.yml
- filename: healthrecordrights-com-openapi-json-api-openapi.yml
  format: yaml
  label: Health Record Rights Openapi.json API
  slug: healthrecordrights-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-openapi-json-api-openapi.yml
- filename: healthrecordrights-com-states-api-openapi.yml
  format: yaml
  label: Health Record Rights States API
  slug: healthrecordrights-com-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-states-api-openapi.yml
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
  domain: healthrecordrights.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 21:09:18 2027 GMT
  host: healthrecordrights.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Health Record Rights Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Health Record Rights, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Health Record Rights
provider_slug: healthrecordrights-com
slug: healthrecordrights-com-domain-security
source_filename: healthrecordrights-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: healthrecordrights.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:09:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: healthrecordrights.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthrecordrights-com/security/healthrecordrights-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Data
- Privacy
- Patient Rights
- Index
---
