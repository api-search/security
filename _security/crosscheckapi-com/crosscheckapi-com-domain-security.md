---
api_specs:
- filename: crosscheckapi-com-accept-api-openapi.yml
  format: yaml
  label: Crosscheck Accept API
  slug: crosscheckapi-com-accept-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-accept-api-openapi.yml
- filename: crosscheckapi-com-accept-lite-api-openapi.yml
  format: yaml
  label: Crosscheck Accept Lite API
  slug: crosscheckapi-com-accept-lite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-accept-lite-api-openapi.yml
- filename: crosscheckapi-com-acceptance-test-api-openapi.yml
  format: yaml
  label: Crosscheck acceptance test API
  slug: crosscheckapi-com-acceptance-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-acceptance-test-api-openapi.yml
- filename: crosscheckapi-com-checks-api-openapi.yml
  format: yaml
  label: Crosscheck Checks API
  slug: crosscheckapi-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-checks-api-openapi.yml
- filename: crosscheckapi-com-draft-review-api-openapi.yml
  format: yaml
  label: Crosscheck draft review API
  slug: crosscheckapi-com-draft-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-draft-review-api-openapi.yml
- filename: crosscheckapi-com-quote-api-openapi.yml
  format: yaml
  label: Crosscheck Quote API
  slug: crosscheckapi-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-quote-api-openapi.yml
- filename: crosscheckapi-com-receipts-api-openapi.yml
  format: yaml
  label: Crosscheck Receipts API
  slug: crosscheckapi-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-receipts-api-openapi.yml
- filename: crosscheckapi-com-sellercheck-api-openapi.yml
  format: yaml
  label: Crosscheck Sellercheck API
  slug: crosscheckapi-com-sellercheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-sellercheck-api-openapi.yml
- filename: crosscheckapi-com-sellerwatch-api-openapi.yml
  format: yaml
  label: Crosscheck Sellerwatch API
  slug: crosscheckapi-com-sellerwatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-sellerwatch-api-openapi.yml
- filename: crosscheckapi-com-skill-security-api-openapi.yml
  format: yaml
  label: Crosscheck skill security API
  slug: crosscheckapi-com-skill-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-skill-security-api-openapi.yml
- filename: crosscheckapi-com-skillcheck-api-openapi.yml
  format: yaml
  label: Crosscheck Skillcheck API
  slug: crosscheckapi-com-skillcheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-skillcheck-api-openapi.yml
- filename: crosscheckapi-com-skillcheck-lite-api-openapi.yml
  format: yaml
  label: Crosscheck Skillcheck Lite API
  slug: crosscheckapi-com-skillcheck-lite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-skillcheck-lite-api-openapi.yml
- filename: crosscheckapi-com-w-api-openapi.yml
  format: yaml
  label: Crosscheck W API
  slug: crosscheckapi-com-w-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-w-api-openapi.yml
- filename: crosscheckapi-com-x402-seller-api-openapi.yml
  format: yaml
  label: Crosscheck x402 seller API
  slug: crosscheckapi-com-x402-seller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosscheckapi-com/openapi/crosscheckapi-com-x402-seller-api-openapi.yml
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
  domain: crosscheckapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 04:42:19 2027 GMT
  host: crosscheckapi.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crosscheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crosscheck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crosscheck
provider_slug: crosscheckapi-com
slug: crosscheckapi-com-domain-security
source_filename: crosscheckapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crosscheckapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 04:42:19 2027 GMT\n  hsts: false\ndomains:\n- domain: crosscheckapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crosscheckapi-com/security/crosscheckapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Verification
- Payments
- x402
- Blockchain
---
