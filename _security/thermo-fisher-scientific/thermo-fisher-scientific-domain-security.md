---
api_specs:
- filename: thermo-fisher-scientific-authentication-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Authentication API
  slug: thermo-fisher-scientific-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-authentication-api-openapi.yml
- filename: thermo-fisher-scientific-entities-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Entities API
  slug: thermo-fisher-scientific-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-entities-api-openapi.yml
- filename: thermo-fisher-scientific-export-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Export API
  slug: thermo-fisher-scientific-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-export-api-openapi.yml
- filename: thermo-fisher-scientific-instrument-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Instrument API
  slug: thermo-fisher-scientific-instrument-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-instrument-api-openapi.yml
- filename: thermo-fisher-scientific-measurements-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Measurements API
  slug: thermo-fisher-scientific-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-measurements-api-openapi.yml
- filename: thermo-fisher-scientific-methods-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Methods API
  slug: thermo-fisher-scientific-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-methods-api-openapi.yml
- filename: thermo-fisher-scientific-results-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Results API
  slug: thermo-fisher-scientific-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-results-api-openapi.yml
- filename: thermo-fisher-scientific-samples-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Samples API
  slug: thermo-fisher-scientific-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-samples-api-openapi.yml
- filename: thermo-fisher-scientific-workflows-api-openapi.yml
  format: yaml
  label: Thermo Fisher Scientific Workflows API
  slug: thermo-fisher-scientific-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thermo-fisher-scientific/openapi/thermo-fisher-scientific-workflows-api-openapi.yml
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
  domain: thermofisher.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
  - notion
  - openai
  - webex
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: www.thermofisher.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: api.thermofisher.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Thermo Fisher Scientific Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thermo Fisher Scientific, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Thermo Fisher Scientific
provider_slug: thermo-fisher-scientific
slug: thermo-fisher-scientific-domain-security
source_filename: thermo-fisher-scientific-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thermofisher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.thermofisher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: thermofisher.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - webex\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thermo-fisher-scientific/security/thermo-fisher-scientific-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Life Sciences
- Laboratory
- Scientific Instruments
- LIMS
- Diagnostics
- Biosciences
- Fortune 500
---
