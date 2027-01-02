---
api_specs:
- filename: aquabyte-behaviour-api-openapi.yml
  format: yaml
  label: Aquabyte Behaviour API
  slug: aquabyte-behaviour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquabyte/openapi/aquabyte-behaviour-api-openapi.yml
- filename: aquabyte-biomass-api-openapi.yml
  format: yaml
  label: Aquabyte Biomass API
  slug: aquabyte-biomass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquabyte/openapi/aquabyte-biomass-api-openapi.yml
- filename: aquabyte-environmental-api-openapi.yml
  format: yaml
  label: Aquabyte Environmental API
  slug: aquabyte-environmental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquabyte/openapi/aquabyte-environmental-api-openapi.yml
- filename: aquabyte-lice-api-openapi.yml
  format: yaml
  label: Aquabyte Lice API
  slug: aquabyte-lice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquabyte/openapi/aquabyte-lice-api-openapi.yml
- filename: aquabyte-sites-api-openapi.yml
  format: yaml
  label: Aquabyte Sites API
  slug: aquabyte-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquabyte/openapi/aquabyte-sites-api-openapi.yml
- filename: aquabyte-welfare-api-openapi.yml
  format: yaml
  label: Aquabyte Welfare API
  slug: aquabyte-welfare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquabyte/openapi/aquabyte-welfare-api-openapi.yml
- filename: aquabyte-pens-api-openapi.yml
  format: yaml
  label: Aquabyte Pens API
  slug: aquabyte-pens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquabyte/openapi/aquabyte-pens-api-openapi.yml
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
  domain: aquabyte.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 22 17:25:33 2027 GMT
  host: www.aquabyte.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 22:35:34 2027 GMT
  host: api.aquabyte.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aquabyte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aquabyte, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aquabyte
provider_slug: aquabyte
slug: aquabyte-domain-security
source_filename: aquabyte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aquabyte.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 17:25:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aquabyte.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 22:35:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: aquabyte.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aquabyte/security/aquabyte-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aquaculture
- Fish Farming
- Computer Vision
- Machine Learning
- Biomass Estimation
- Sea Lice
- Fish Welfare
- Environmental Monitoring
- AgTech
- Norway
- Salmon
- Data
---
