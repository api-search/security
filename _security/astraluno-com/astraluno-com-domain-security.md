---
api_specs:
- filename: astraluno-com-chart-api-openapi.yml
  format: yaml
  label: Astraluno Chart API
  slug: astraluno-com-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-chart-api-openapi.yml
- filename: astraluno-com-ingresses-api-openapi.yml
  format: yaml
  label: Astraluno Ingresses API
  slug: astraluno-com-ingresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-ingresses-api-openapi.yml
- filename: astraluno-com-lunations-api-openapi.yml
  format: yaml
  label: Astraluno Lunations API
  slug: astraluno-com-lunations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-lunations-api-openapi.yml
- filename: astraluno-com-openapi-json-api-openapi.yml
  format: yaml
  label: Astraluno Openapi.json API
  slug: astraluno-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-openapi-json-api-openapi.yml
- filename: astraluno-com-places-api-openapi.yml
  format: yaml
  label: Astraluno Places API
  slug: astraluno-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-places-api-openapi.yml
- filename: astraluno-com-readings-api-openapi.yml
  format: yaml
  label: Astraluno Readings API
  slug: astraluno-com-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-readings-api-openapi.yml
- filename: astraluno-com-retrogrades-api-openapi.yml
  format: yaml
  label: Astraluno Retrogrades API
  slug: astraluno-com-retrogrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-retrogrades-api-openapi.yml
- filename: astraluno-com-sky-api-openapi.yml
  format: yaml
  label: Astraluno Sky API
  slug: astraluno-com-sky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-sky-api-openapi.yml
- filename: astraluno-com-sun-sign-api-openapi.yml
  format: yaml
  label: Astraluno Sun Sign API
  slug: astraluno-com-sun-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraluno-com/openapi/astraluno-com-sun-sign-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: astraluno.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 07:50:40 2027 GMT
  host: astraluno.com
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
name: Astraluno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astraluno, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Astraluno
provider_slug: astraluno-com
slug: astraluno-com-domain-security
source_filename: astraluno-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astraluno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 07:50:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: astraluno.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astraluno-com/security/astraluno-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Astrology
- Birth Chart
- Horoscope
---
