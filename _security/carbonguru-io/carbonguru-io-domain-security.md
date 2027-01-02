---
api_specs:
- filename: carbonguru-io-analysis-api-openapi.yml
  format: yaml
  label: CarbonGuru Analysis API
  slug: carbonguru-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-analysis-api-openapi.yml
- filename: carbonguru-io-history-api-openapi.yml
  format: yaml
  label: CarbonGuru History API
  slug: carbonguru-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-history-api-openapi.yml
- filename: carbonguru-io-offsets-api-openapi.yml
  format: yaml
  label: CarbonGuru Offsets API
  slug: carbonguru-io-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-offsets-api-openapi.yml
- filename: carbonguru-io-reference-api-openapi.yml
  format: yaml
  label: CarbonGuru Reference API
  slug: carbonguru-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-reference-api-openapi.yml
- filename: carbonguru-io-service-api-openapi.yml
  format: yaml
  label: CarbonGuru Service API
  slug: carbonguru-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-service-api-openapi.yml
- filename: carbonguru-io-store-api-openapi.yml
  format: yaml
  label: CarbonGuru Store API
  slug: carbonguru-io-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-store-api-openapi.yml
- filename: carbonguru-io-webhooks-api-openapi.yml
  format: yaml
  label: CarbonGuru Webhooks API
  slug: carbonguru-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-webhooks-api-openapi.yml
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
  domain: carbonguru.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Jan 20 19:47:16 2027 GMT
  host: carbonguru.io
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CarbonGuru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarbonGuru, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CarbonGuru
provider_slug: carbonguru-io
slug: carbonguru-io-domain-security
source_filename: carbonguru-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carbonguru.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 19:47:16 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: carbonguru.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carbonguru-io/security/carbonguru-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Carbon Footprinting
- Automated Offsetting
- E-Commerce
- Marketplace
- B2B
- Consumer
- Sustainability
---
