---
api_specs:
- filename: deadends-dev-countries-json-api-openapi.yml
  format: yaml
  label: deadends.dev Countries.json API
  slug: deadends-dev-countries-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deadends-dev/openapi/deadends-dev-countries-json-api-openapi.yml
- filename: deadends-dev-country-api-openapi.yml
  format: yaml
  label: deadends.dev Country API
  slug: deadends-dev-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deadends-dev/openapi/deadends-dev-country-api-openapi.yml
- filename: deadends-dev-deadends-dev-api-api-openapi.yml
  format: yaml
  label: deadends.dev Deadends.dev API
  slug: deadends-dev-deadends-dev-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deadends-dev/openapi/deadends-dev-deadends-dev-api-api-openapi.yml
- filename: deadends-dev-errors-ndjson-api-openapi.yml
  format: yaml
  label: deadends.dev Errors.ndjson API
  slug: deadends-dev-errors-ndjson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deadends-dev/openapi/deadends-dev-errors-ndjson-api-openapi.yml
- filename: deadends-dev-index-json-api-openapi.yml
  format: yaml
  label: deadends.dev Index.json API
  slug: deadends-dev-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deadends-dev/openapi/deadends-dev-index-json-api-openapi.yml
- filename: deadends-dev-match-json-api-openapi.yml
  format: yaml
  label: deadends.dev Match.json API
  slug: deadends-dev-match-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deadends-dev/openapi/deadends-dev-match-json-api-openapi.yml
- filename: deadends-dev-stats-json-api-openapi.yml
  format: yaml
  label: deadends.dev Stats.json API
  slug: deadends-dev-stats-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deadends-dev/openapi/deadends-dev-stats-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deadends.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 01:31:38 2027 GMT
  host: deadends.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: deadends.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for deadends.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: deadends.dev
provider_slug: deadends-dev
slug: deadends-dev-domain-security
source_filename: deadends-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deadends.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:31:38 2027 GMT\n  hsts: false\ndomains:\n- domain: deadends.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deadends-dev/security/deadends-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Error Database
- Debugging
- Open Source
---
