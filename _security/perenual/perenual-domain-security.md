---
api_specs:
- filename: perenual-care-api-openapi.yml
  format: yaml
  label: Perenual Care API
  slug: perenual-care-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perenual/openapi/perenual-care-api-openapi.yml
- filename: perenual-maps-api-openapi.yml
  format: yaml
  label: Perenual Maps API
  slug: perenual-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perenual/openapi/perenual-maps-api-openapi.yml
- filename: perenual-pests-api-openapi.yml
  format: yaml
  label: Perenual Pests API
  slug: perenual-pests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perenual/openapi/perenual-pests-api-openapi.yml
- filename: perenual-species-api-openapi.yml
  format: yaml
  label: Perenual Species API
  slug: perenual-species-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perenual/openapi/perenual-species-api-openapi.yml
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
  domain: perenual.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 14:31:52 2027 GMT
  host: perenual.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Perenual Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perenual, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Perenual
provider_slug: perenual
slug: perenual-domain-security
source_filename: perenual-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perenual.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:31:52 2027 GMT\n  hsts: false\ndomains:\n- domain: perenual.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perenual/security/perenual-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Plants
- Botany
- Gardening
- Horticulture
---
