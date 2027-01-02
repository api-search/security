---
api_specs:
- filename: einvoicewiz-com-facturx-api-openapi.yml
  format: yaml
  label: einvoicewiz Facturx API
  slug: einvoicewiz-com-facturx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-facturx-api-openapi.yml
- filename: einvoicewiz-com-generate-api-openapi.yml
  format: yaml
  label: einvoicewiz Generate API
  slug: einvoicewiz-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-generate-api-openapi.yml
- filename: einvoicewiz-com-me-api-openapi.yml
  format: yaml
  label: einvoicewiz Me API
  slug: einvoicewiz-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-me-api-openapi.yml
- filename: einvoicewiz-com-signup-api-openapi.yml
  format: yaml
  label: einvoicewiz Signup API
  slug: einvoicewiz-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-signup-api-openapi.yml
- filename: einvoicewiz-com-validate-api-openapi.yml
  format: yaml
  label: einvoicewiz Validate API
  slug: einvoicewiz-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-validate-api-openapi.yml
- filename: einvoicewiz-com-verify-api-openapi.yml
  format: yaml
  label: einvoicewiz Verify API
  slug: einvoicewiz-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: einvoicewiz.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 13:26:05 2027 GMT
  host: einvoicewiz.com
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
name: einvoicewiz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for einvoicewiz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: einvoicewiz
provider_slug: einvoicewiz-com
slug: einvoicewiz-com-domain-security
source_filename: einvoicewiz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: einvoicewiz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:26:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: einvoicewiz.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/einvoicewiz-com/security/einvoicewiz-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Invoicing
- E-invoice
- Conversion
- European
- Compliance
- Fintech
---
