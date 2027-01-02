---
api_specs:
- filename: food-and-drug-administration-animal-veterinary-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Animal & Veterinary API
  slug: food-and-drug-administration-animal-veterinary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-animal-veterinary-api-openapi.yml
- filename: food-and-drug-administration-device-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Device API
  slug: food-and-drug-administration-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-device-api-openapi.yml
- filename: food-and-drug-administration-drug-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Drug API
  slug: food-and-drug-administration-drug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-drug-api-openapi.yml
- filename: food-and-drug-administration-food-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Food API
  slug: food-and-drug-administration-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-food-api-openapi.yml
- filename: food-and-drug-administration-other-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Other API
  slug: food-and-drug-administration-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-other-api-openapi.yml
- filename: food-and-drug-administration-tobacco-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Tobacco API
  slug: food-and-drug-administration-tobacco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-tobacco-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fda.gov
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - cisco
  - microsoft
  - openai
  - webex
hosts:
- cert_expires: Jun  5 16:27:15 2027 GMT
  host: www.fda.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 21:21:06 2027 GMT
  host: open.fda.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 18 11:21:29 2027 GMT
  host: api.fda.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Food and Drug Administration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Food and Drug Administration, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Food and Drug Administration
provider_slug: food-and-drug-administration
slug: food-and-drug-administration-domain-security
source_filename: food-and-drug-administration-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 16:27:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open.fda.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 21:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:21:29 2027 GMT\n  hsts: null\ndomains:\n- domain: fda.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - cisco\n  - microsoft\n  - openai\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/food-and-drug-administration/security/food-and-drug-administration-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Drugs
- Devices
- Federal Government
- Food Safety
- Public Data
- Recalls
- Adverse Events
---
