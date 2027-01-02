---
api_specs:
- filename: quotewise-io-assertions-api-openapi.yml
  format: yaml
  label: Quotewise Assertions API
  slug: quotewise-io-assertions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-assertions-api-openapi.yml
- filename: quotewise-io-auth-api-openapi.yml
  format: yaml
  label: Quotewise Auth API
  slug: quotewise-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-auth-api-openapi.yml
- filename: quotewise-io-collections-api-openapi.yml
  format: yaml
  label: Quotewise Collections API
  slug: quotewise-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-collections-api-openapi.yml
- filename: quotewise-io-curation-api-openapi.yml
  format: yaml
  label: Quotewise Curation API
  slug: quotewise-io-curation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-curation-api-openapi.yml
- filename: quotewise-io-errors-api-openapi.yml
  format: yaml
  label: Quotewise Errors API
  slug: quotewise-io-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-errors-api-openapi.yml
- filename: quotewise-io-moderation-api-openapi.yml
  format: yaml
  label: Quotewise Moderation API
  slug: quotewise-io-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-moderation-api-openapi.yml
- filename: quotewise-io-originators-api-openapi.yml
  format: yaml
  label: Quotewise Originators API
  slug: quotewise-io-originators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-originators-api-openapi.yml
- filename: quotewise-io-quote-relations-api-openapi.yml
  format: yaml
  label: Quotewise Quote Relations API
  slug: quotewise-io-quote-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-quote-relations-api-openapi.yml
- filename: quotewise-io-quotes-api-openapi.yml
  format: yaml
  label: Quotewise Quotes API
  slug: quotewise-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-quotes-api-openapi.yml
- filename: quotewise-io-relations-api-openapi.yml
  format: yaml
  label: Quotewise Relations API
  slug: quotewise-io-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-relations-api-openapi.yml
- filename: quotewise-io-subscription-api-openapi.yml
  format: yaml
  label: Quotewise Subscription API
  slug: quotewise-io-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-subscription-api-openapi.yml
- filename: quotewise-io-tags-api-openapi.yml
  format: yaml
  label: Quotewise Tags API
  slug: quotewise-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-tags-api-openapi.yml
- filename: quotewise-io-tokens-api-openapi.yml
  format: yaml
  label: Quotewise Tokens API
  slug: quotewise-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-tokens-api-openapi.yml
- filename: quotewise-io-user-api-openapi.yml
  format: yaml
  label: Quotewise User API
  slug: quotewise-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quotewise.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 08:09:49 2027 GMT
  host: quotewise.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 08:09:49 2027 GMT
  host: api.quotewise.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quotewise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quotewise, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quotewise
provider_slug: quotewise-io
slug: quotewise-io-domain-security
source_filename: quotewise-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quotewise.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:09:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.quotewise.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:09:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quotewise.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quotewise-io/security/quotewise-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quote Search
- Semantic Search
- Artificial Intelligence
- OpenAPI
- Data Platform
---
