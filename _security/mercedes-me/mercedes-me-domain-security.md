---
api_specs:
- filename: mercedes-me-components-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Components API
  slug: mercedes-me-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-components-api-openapi.yml
- filename: mercedes-me-configurations-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Configurations API
  slug: mercedes-me-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-configurations-api-openapi.yml
- filename: mercedes-me-dealer-search-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Dealer search API
  slug: mercedes-me-dealer-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-dealer-search-api-openapi.yml
- filename: mercedes-me-diagnostic-trouble-code-dtc-snapshots-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Diagnostic Trouble Code (DTC) Snapshots API
  slug: mercedes-me-diagnostic-trouble-code-dtc-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-diagnostic-trouble-code-dtc-snapshots-api-openapi.yml
- filename: mercedes-me-diagnostic-trouble-codes-dtc-s-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Diagnostic Trouble Codes (DTC's) API
  slug: mercedes-me-diagnostic-trouble-codes-dtc-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-diagnostic-trouble-codes-dtc-s-api-openapi.yml
- filename: mercedes-me-electronical-control-units-ecu-s-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Electronical Control Units (ECU's) API
  slug: mercedes-me-electronical-control-units-ecu-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-electronical-control-units-ecu-s-api-openapi.yml
- filename: mercedes-me-images-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Images API
  slug: mercedes-me-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-images-api-openapi.yml
- filename: mercedes-me-perspectives-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Perspectives API
  slug: mercedes-me-perspectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-perspectives-api-openapi.yml
- filename: mercedes-me-references-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me References API
  slug: mercedes-me-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-references-api-openapi.yml
- filename: mercedes-me-resources-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Resources API
  slug: mercedes-me-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-resources-api-openapi.yml
- filename: mercedes-me-saved-configurations-api-openapi.yml
  format: yaml
  label: Mercedes-Benz Mercedes me Saved configurations API
  slug: mercedes-me-saved-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercedes-me/openapi/mercedes-me-saved-configurations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mercedes-benz.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 20 04:30:08 2027 GMT
  host: developer.mercedes-benz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 02:24:46 2027 GMT
  host: api.mercedes-benz.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mercedes-Benz Mercedes me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mercedes-Benz Mercedes me, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mercedes-Benz Mercedes me
provider_slug: mercedes-me
slug: mercedes-me-domain-security
source_filename: mercedes-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.mercedes-benz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:30:08 2027 GMT\n  hsts: false\n- host: api.mercedes-benz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 02:24:46 2027 GMT\n  hsts: null\ndomains:\n- domain: mercedes-benz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mercedes-me/security/mercedes-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Connected Vehicles
- Daimler
- Fleet Management
- Mercedes me
- Mercedes-Benz
- OEM
- Telematics
- Vehicle Data
---
