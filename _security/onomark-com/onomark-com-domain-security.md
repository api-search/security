---
api_specs:
- filename: onomark-com-bundles-api-openapi.yml
  format: yaml
  label: ONOMARK Bundles API
  slug: onomark-com-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-bundles-api-openapi.yml
- filename: onomark-com-companies-api-openapi.yml
  format: yaml
  label: ONOMARK Companies API
  slug: onomark-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-companies-api-openapi.yml
- filename: onomark-com-compliance-api-openapi.yml
  format: yaml
  label: ONOMARK Compliance API
  slug: onomark-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-compliance-api-openapi.yml
- filename: onomark-com-procurement-api-openapi.yml
  format: yaml
  label: ONOMARK Procurement API
  slug: onomark-com-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-procurement-api-openapi.yml
- filename: onomark-com-trademarks-api-openapi.yml
  format: yaml
  label: ONOMARK Trademarks API
  slug: onomark-com-trademarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-trademarks-api-openapi.yml
- filename: onomark-com-validation-api-openapi.yml
  format: yaml
  label: ONOMARK Validation API
  slug: onomark-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-validation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onomark.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 23 18:28:32 2027 GMT
  host: onomark.com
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
name: ONOMARK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ONOMARK, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ONOMARK
provider_slug: onomark-com
slug: onomark-com-domain-security
source_filename: onomark-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onomark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 18:28:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: onomark.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onomark-com/security/onomark-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Trademarks
- Brand Protection
- VAT Validation
- IBAN Validation
- Email Verification
- Name Check
- VIES
- Europe
---
