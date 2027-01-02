---
api_specs:
- filename: green-web-foundation-api-token-auth-api-openapi.yml
  format: yaml
  label: Green Web Foundation API Token Auth API
  slug: green-web-foundation-api-token-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-api-token-auth-api-openapi.yml
- filename: green-web-foundation-as-network-api-openapi.yml
  format: yaml
  label: Green Web Foundation AS Network API
  slug: green-web-foundation-as-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-as-network-api-openapi.yml
- filename: green-web-foundation-batch-api-openapi.yml
  format: yaml
  label: Green Web Foundation Batch API
  slug: green-web-foundation-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-batch-api-openapi.yml
- filename: green-web-foundation-data-api-openapi.yml
  format: yaml
  label: Green Web Foundation Data API
  slug: green-web-foundation-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-data-api-openapi.yml
- filename: green-web-foundation-greencheck-api-openapi.yml
  format: yaml
  label: Green Web Foundation Greencheck API
  slug: green-web-foundation-greencheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-greencheck-api-openapi.yml
- filename: green-web-foundation-greencheckmulti-api-openapi.yml
  format: yaml
  label: Green Web Foundation Greencheckmulti API
  slug: green-web-foundation-greencheckmulti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-greencheckmulti-api-openapi.yml
- filename: green-web-foundation-ip-carbon-intensity-api-openapi.yml
  format: yaml
  label: Green Web Foundation IP Carbon Intensity API
  slug: green-web-foundation-ip-carbon-intensity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-ip-carbon-intensity-api-openapi.yml
- filename: green-web-foundation-ip-range-api-openapi.yml
  format: yaml
  label: Green Web Foundation IP Range API
  slug: green-web-foundation-ip-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-ip-range-api-openapi.yml
- filename: green-web-foundation-json-schema-api-openapi.yml
  format: yaml
  label: Green Web Foundation Json Schema API
  slug: green-web-foundation-json-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-json-schema-api-openapi.yml
- filename: green-web-foundation-validate-api-openapi.yml
  format: yaml
  label: Green Web Foundation Validate API
  slug: green-web-foundation-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-validate-api-openapi.yml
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
  domain: thegreenwebfoundation.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:08:03 2027 GMT
  host: thegreenwebfoundation.org
  hsts: false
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
- cert_expires: Feb  9 18:19:32 2027 GMT
  host: developers.thegreenwebfoundation.org
  hsts: false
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
- cert_expires: Feb  5 17:15:28 2027 GMT
  host: api.thegreenwebfoundation.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Green Web Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Green Web Foundation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Green Web Foundation
provider_slug: green-web-foundation
slug: green-web-foundation-domain-security
source_filename: green-web-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thegreenwebfoundation.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:08:03 2027 GMT\n  hsts: false\n- host: developers.thegreenwebfoundation.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:19:32 2027 GMT\n  hsts: false\n- host: api.thegreenwebfoundation.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 17:15:28 2027 GMT\n  hsts: false\ndomains:\n- domain: thegreenwebfoundation.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/green-web-foundation/security/green-web-foundation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Sustainability
- Green Hosting
- Carbon Emissions
- Climate
- Open Data
- Non-Profit
---
