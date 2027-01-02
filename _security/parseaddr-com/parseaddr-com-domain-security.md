---
api_specs:
- filename: parseaddr-com-checkout-api-openapi.yml
  format: yaml
  label: parseaddr-com Checkout API
  slug: parseaddr-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-checkout-api-openapi.yml
- filename: parseaddr-com-credits-api-openapi.yml
  format: yaml
  label: parseaddr-com Credits API
  slug: parseaddr-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-credits-api-openapi.yml
- filename: parseaddr-com-expand-api-openapi.yml
  format: yaml
  label: parseaddr-com Expand API
  slug: parseaddr-com-expand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-expand-api-openapi.yml
- filename: parseaddr-com-health-api-openapi.yml
  format: yaml
  label: parseaddr-com Health API
  slug: parseaddr-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-health-api-openapi.yml
- filename: parseaddr-com-parse-api-openapi.yml
  format: yaml
  label: parseaddr-com Parse API
  slug: parseaddr-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-parse-api-openapi.yml
- filename: parseaddr-com-signup-api-openapi.yml
  format: yaml
  label: parseaddr-com Signup API
  slug: parseaddr-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-signup-api-openapi.yml
- filename: parseaddr-com-usage-api-openapi.yml
  format: yaml
  label: parseaddr-com Usage API
  slug: parseaddr-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parseaddr.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 20:15:28 2027 GMT
  host: parseaddr.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 20:15:36 2027 GMT
  host: api.parseaddr.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: parseaddr-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for parseaddr-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: parseaddr-com
provider_slug: parseaddr-com
slug: parseaddr-com-domain-security
source_filename: parseaddr-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parseaddr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:15:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.parseaddr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:15:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: parseaddr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parseaddr-com/security/parseaddr-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Address
- Parsing
- libpostal
---
