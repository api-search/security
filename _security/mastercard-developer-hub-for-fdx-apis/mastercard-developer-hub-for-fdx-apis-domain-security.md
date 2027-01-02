---
api_specs:
- filename: mastercard-developer-hub-for-fdx-apis-application-check-controller-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Application Check Controller API
  slug: mastercard-developer-hub-for-fdx-apis-application-check-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-application-check-controller-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-consent-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Consent API
  slug: mastercard-developer-hub-for-fdx-apis-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-consent-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-data-resource-apis-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Data Resource APIs API
  slug: mastercard-developer-hub-for-fdx-apis-data-resource-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-data-resource-apis-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-dynamic-client-registration-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Dynamic Client Registration API
  slug: mastercard-developer-hub-for-fdx-apis-dynamic-client-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-dynamic-client-registration-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-non-par-authorize-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Non PAR Authorize API
  slug: mastercard-developer-hub-for-fdx-apis-non-par-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-non-par-authorize-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-par-rar-authorize-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs PAR+RAR Authorize API
  slug: mastercard-developer-hub-for-fdx-apis-par-rar-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-par-rar-authorize-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-resource-token-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Resource Token API
  slug: mastercard-developer-hub-for-fdx-apis-resource-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-resource-token-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-token-introspection-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Token Introspection API
  slug: mastercard-developer-hub-for-fdx-apis-token-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-token-introspection-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-upload-data-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Upload Data API
  slug: mastercard-developer-hub-for-fdx-apis-upload-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-upload-data-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-user-apis-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs User APIs API
  slug: mastercard-developer-hub-for-fdx-apis-user-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-user-apis-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mastercard.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - openai
  - postman
  - slack
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: mastercard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: developer.mastercard.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mastercard Developer Hub for FDX APIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mastercard Developer Hub for FDX APIs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mastercard Developer Hub for FDX APIs
provider_slug: mastercard-developer-hub-for-fdx-apis
slug: mastercard-developer-hub-for-fdx-apis-domain-security
source_filename: mastercard-developer-hub-for-fdx-apis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mastercard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\n- host: developer.mastercard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\ndomains:\n- domain: mastercard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - openai\n  - postman\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/security/mastercard-developer-hub-for-fdx-apis-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Banking
- FDX
- Open Banking
---
