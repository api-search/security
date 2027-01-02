---
api_specs:
- filename: acrios-com-firmware-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Firmware API
  slug: acrios-com-firmware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-firmware-api-openapi.yml
- filename: acrios-com-groups-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Groups API
  slug: acrios-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-groups-api-openapi.yml
- filename: acrios-com-lua-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Lua API
  slug: acrios-com-lua-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-lua-api-openapi.yml
- filename: acrios-com-meters-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Meters API
  slug: acrios-com-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-meters-api-openapi.yml
- filename: acrios-com-other-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Other API
  slug: acrios-com-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-other-api-openapi.yml
- filename: acrios-com-others-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Others API
  slug: acrios-com-others-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-others-api-openapi.yml
- filename: acrios-com-parsers-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Parsers API
  slug: acrios-com-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-parsers-api-openapi.yml
- filename: acrios-com-units-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Units API
  slug: acrios-com-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-units-api-openapi.yml
- filename: acrios-com-user-api-openapi.yml
  format: yaml
  label: ACRIOS Systems User API
  slug: acrios-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acrios.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 16:09:12 2027 GMT
  host: acrios.com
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
name: ACRIOS Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACRIOS Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ACRIOS Systems
provider_slug: acrios-com
slug: acrios-com-domain-security
source_filename: acrios-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acrios.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 16:09:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acrios.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acrios-com/security/acrios-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IoT
- Smart Metering
- LoRaWAN
- NB-IoT
- M-Bus
- Utilities
- Hardware
---
