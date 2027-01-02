---
api_specs:
- filename: herald-applications-api-openapi.yml
  format: yaml
  label: Herald Applications API
  slug: herald-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-applications-api-openapi.yml
- filename: herald-authentication-api-openapi.yml
  format: yaml
  label: Herald Authentication API
  slug: herald-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-authentication-api-openapi.yml
- filename: herald-classifications-api-openapi.yml
  format: yaml
  label: Herald Classifications API
  slug: herald-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-classifications-api-openapi.yml
- filename: herald-distributors-api-openapi.yml
  format: yaml
  label: Herald Distributors API
  slug: herald-distributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-distributors-api-openapi.yml
- filename: herald-files-api-openapi.yml
  format: yaml
  label: Herald Files API
  slug: herald-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-files-api-openapi.yml
- filename: herald-producers-api-openapi.yml
  format: yaml
  label: Herald Producers API
  slug: herald-producers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-producers-api-openapi.yml
- filename: herald-products-api-openapi.yml
  format: yaml
  label: Herald Products API
  slug: herald-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-products-api-openapi.yml
- filename: herald-quotes-api-openapi.yml
  format: yaml
  label: Herald Quotes API
  slug: herald-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-quotes-api-openapi.yml
- filename: herald-submissions-api-openapi.yml
  format: yaml
  label: Herald Submissions API
  slug: herald-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-submissions-api-openapi.yml
- filename: herald-webhooks-api-openapi.yml
  format: yaml
  label: Herald Webhooks API
  slug: herald-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herald/openapi/herald-webhooks-api-openapi.yml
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
  domain: heraldapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 20:06:36 2027 GMT
  host: www.heraldapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 13:01:48 2027 GMT
  host: docs.heraldapi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.heraldapi.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Herald Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Herald, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Herald
provider_slug: herald
slug: herald-domain-security
source_filename: herald-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heraldapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:06:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.heraldapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 13:01:48 2027 GMT\n  hsts: null\n- host: api.heraldapi.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: heraldapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/herald/security/herald-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Insurtech
- Commercial Insurance
- Quoting
- Carrier
---
