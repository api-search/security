---
api_specs:
- filename: vincario-vin-decoder-api-openapi.yml
  format: yaml
  label: Vincario VIN Decoder API
  slug: vincario-vin-decoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vincario/openapi/vincario-vin-decoder-api-openapi.yml
- filename: vincario-oem-vin-lookup-api-openapi.yml
  format: yaml
  label: Vincario OEM VIN Lookup API
  slug: vincario-oem-vin-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vincario/openapi/vincario-oem-vin-lookup-api-openapi.yml
- filename: vincario-oem-service-history-api-openapi.yml
  format: yaml
  label: Vincario OEM Service History API
  slug: vincario-oem-service-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vincario/openapi/vincario-oem-service-history-api-openapi.yml
- filename: vincario-vehicle-market-value-api-openapi.yml
  format: yaml
  label: Vincario Vehicle Market Value API
  slug: vincario-vehicle-market-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vincario/openapi/vincario-vehicle-market-value-api-openapi.yml
- filename: vincario-stolen-check-api-openapi.yml
  format: yaml
  label: Vincario Stolen Check API
  slug: vincario-stolen-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vincario/openapi/vincario-stolen-check-api-openapi.yml
- filename: vincario-get-balance-api-openapi.yml
  format: yaml
  label: Vincario Credit Balance API
  slug: vincario-get-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vincario/openapi/vincario-get-balance-api-openapi.yml
- filename: vincario-enums-api-openapi.yml
  format: yaml
  label: Vincario Enums API
  slug: vincario-enums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vincario/openapi/vincario-enums-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vincario.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 12:27:00 2027 GMT
  host: vincario.com
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 12:14:51 2027 GMT
  host: api.vincario.com
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vincario Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vincario, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Vincario
provider_slug: vincario
slug: vincario-domain-security
source_filename: vincario-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vincario.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:27:00 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\n- host: api.vincario.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:14:51 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\ndomains:\n- domain: vincario.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vincario/security/vincario-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- VIN
- Vehicle Data
- Automotive
- VIN Decoding
- Market Value
---
