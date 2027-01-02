---
api_specs:
- filename: what3words-autosuggest-api-openapi.yml
  format: yaml
  label: what3words Autosuggest API
  slug: what3words-autosuggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/what3words/openapi/what3words-autosuggest-api-openapi.yml
- filename: what3words-available-languages-api-openapi.yml
  format: yaml
  label: what3words Available Languages API
  slug: what3words-available-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/what3words/openapi/what3words-available-languages-api-openapi.yml
- filename: what3words-convert-to-3wa-api-openapi.yml
  format: yaml
  label: what3words Convert To 3wa API
  slug: what3words-convert-to-3wa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/what3words/openapi/what3words-convert-to-3wa-api-openapi.yml
- filename: what3words-convert-to-coordinates-api-openapi.yml
  format: yaml
  label: what3words Convert To Coordinates API
  slug: what3words-convert-to-coordinates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/what3words/openapi/what3words-convert-to-coordinates-api-openapi.yml
- filename: what3words-grid-section-api-openapi.yml
  format: yaml
  label: what3words Grid Section API
  slug: what3words-grid-section-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/what3words/openapi/what3words-grid-section-api-openapi.yml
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
  domain: what3words.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: what3words.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: developer.what3words.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: api.what3words.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: what3words Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for what3words, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: what3words
provider_slug: what3words
slug: what3words-domain-security
source_filename: what3words-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: what3words.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\n- host: developer.what3words.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\n- host: api.what3words.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: what3words.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/what3words/security/what3words-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Geocoding
- Addressing
- Location
- Three Word Address
- Maps
- Geospatial
---
