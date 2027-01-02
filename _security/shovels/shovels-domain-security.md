---
api_specs:
- filename: shovels-addresses-api-openapi.yml
  format: yaml
  label: Shovels Addresses API
  slug: shovels-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shovels/openapi/shovels-addresses-api-openapi.yml
- filename: shovels-contractors-api-openapi.yml
  format: yaml
  label: Shovels Contractors API
  slug: shovels-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shovels/openapi/shovels-contractors-api-openapi.yml
- filename: shovels-geography-api-openapi.yml
  format: yaml
  label: Shovels Geography API
  slug: shovels-geography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shovels/openapi/shovels-geography-api-openapi.yml
- filename: shovels-lists-api-openapi.yml
  format: yaml
  label: Shovels Lists API
  slug: shovels-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shovels/openapi/shovels-lists-api-openapi.yml
- filename: shovels-meta-api-openapi.yml
  format: yaml
  label: Shovels Meta API
  slug: shovels-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shovels/openapi/shovels-meta-api-openapi.yml
- filename: shovels-permits-api-openapi.yml
  format: yaml
  label: Shovels Permits API
  slug: shovels-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shovels/openapi/shovels-permits-api-openapi.yml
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
  domain: shovels.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
  - openai
hosts:
- cert_expires: Mar  8 19:54:28 2027 GMT
  host: www.shovels.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: api.shovels.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Shovels Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shovels, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shovels
provider_slug: shovels
slug: shovels-domain-security
source_filename: shovels-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shovels.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:54:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.shovels.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: shovels.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shovels/security/shovels-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction
- Building Permits
- Contractors
- Real Estate
- Property Data
- Market Intelligence
---
