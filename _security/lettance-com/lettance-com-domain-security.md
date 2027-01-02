---
api_specs:
- filename: lettance-com-openapi.json
  format: json
  label: Lettance Public API
  slug: lettance-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-openapi.json
- filename: lettance-com-address-check-api-openapi.yml
  format: yaml
  label: lettance-com Address check API
  slug: lettance-com-address-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-address-check-api-openapi.yml
- filename: lettance-com-compare-and-market-api-openapi.yml
  format: yaml
  label: lettance-com Compare and market API
  slug: lettance-com-compare-and-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-compare-and-market-api-openapi.yml
- filename: lettance-com-councils-api-openapi.yml
  format: yaml
  label: lettance-com Councils API
  slug: lettance-com-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-councils-api-openapi.yml
- filename: lettance-com-rental-plan-api-openapi.yml
  format: yaml
  label: lettance-com Rental plan API
  slug: lettance-com-rental-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-rental-plan-api-openapi.yml
- filename: lettance-com-rules-api-openapi.yml
  format: yaml
  label: lettance-com Rules API
  slug: lettance-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lettance-com/openapi/lettance-com-rules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lettance.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 22:18:29 2027 GMT
  host: lettance.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: lettance-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lettance-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: lettance-com
provider_slug: lettance-com
slug: lettance-com-domain-security
source_filename: lettance-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lettance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 22:18:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lettance.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lettance-com/security/lettance-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Leasing
- Subscription
- Automation
---
