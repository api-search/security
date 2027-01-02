---
api_specs:
- filename: getfreecarcheck-co-uk-defects-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Defects API
  slug: getfreecarcheck-co-uk-defects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-defects-api-openapi.yml
- filename: getfreecarcheck-co-uk-emissions-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Emissions API
  slug: getfreecarcheck-co-uk-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-emissions-api-openapi.yml
- filename: getfreecarcheck-co-uk-mileage-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Mileage API
  slug: getfreecarcheck-co-uk-mileage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-mileage-api-openapi.yml
- filename: getfreecarcheck-co-uk-models-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Models API
  slug: getfreecarcheck-co-uk-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-models-api-openapi.yml
- filename: getfreecarcheck-co-uk-national-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck National API
  slug: getfreecarcheck-co-uk-national-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-national-api-openapi.yml
- filename: getfreecarcheck-co-uk-rankings-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Rankings API
  slug: getfreecarcheck-co-uk-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-rankings-api-openapi.yml
- filename: getfreecarcheck-co-uk-recalls-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Recalls API
  slug: getfreecarcheck-co-uk-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-recalls-api-openapi.yml
- filename: getfreecarcheck-co-uk-reliability-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Reliability API
  slug: getfreecarcheck-co-uk-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-reliability-api-openapi.yml
- filename: getfreecarcheck-co-uk-tax-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Tax API
  slug: getfreecarcheck-co-uk-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-tax-api-openapi.yml
- filename: getfreecarcheck-co-uk-usage-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Usage API
  slug: getfreecarcheck-co-uk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-usage-api-openapi.yml
- filename: getfreecarcheck-co-uk-vehicles-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Vehicles API
  slug: getfreecarcheck-co-uk-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-vehicles-api-openapi.yml
- filename: getfreecarcheck-co-uk-zones-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Zones API
  slug: getfreecarcheck-co-uk-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: getfreecarcheck.co.uk
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 14:25:09 2027 GMT
  host: getfreecarcheck.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:25:09 2027 GMT
  host: api.getfreecarcheck.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GetFreeCarCheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetFreeCarCheck, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: GetFreeCarCheck
provider_slug: getfreecarcheck-co-uk
slug: getfreecarcheck-co-uk-domain-security
source_filename: getfreecarcheck-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getfreecarcheck.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:25:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.getfreecarcheck.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:25:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getfreecarcheck.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getfreecarcheck-co-uk/security/getfreecarcheck-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Vehicle History
- MOT Checks
- Emissions
- Vehicle Tax
- Safety Recalls
- Reliability Index
---
