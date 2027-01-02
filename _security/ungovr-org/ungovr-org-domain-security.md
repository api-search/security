---
api_specs:
- filename: ungovr-org-ai-laws-api-openapi.yml
  format: yaml
  label: UnGovr Ai Laws API
  slug: ungovr-org-ai-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-ai-laws-api-openapi.yml
- filename: ungovr-org-cgj-api-openapi.yml
  format: yaml
  label: UnGovr Cgj API
  slug: ungovr-org-cgj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-cgj-api-openapi.yml
- filename: ungovr-org-crosswalk-api-openapi.yml
  format: yaml
  label: UnGovr Crosswalk API
  slug: ungovr-org-crosswalk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-crosswalk-api-openapi.yml
- filename: ungovr-org-entities-api-openapi.yml
  format: yaml
  label: UnGovr Entities API
  slug: ungovr-org-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-entities-api-openapi.yml
- filename: ungovr-org-laws-api-openapi.yml
  format: yaml
  label: UnGovr Laws API
  slug: ungovr-org-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-laws-api-openapi.yml
- filename: ungovr-org-meta-api-openapi.yml
  format: yaml
  label: UnGovr Meta API
  slug: ungovr-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-meta-api-openapi.yml
- filename: ungovr-org-names-api-openapi.yml
  format: yaml
  label: UnGovr Names API
  slug: ungovr-org-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-names-api-openapi.yml
- filename: ungovr-org-products-api-openapi.yml
  format: yaml
  label: UnGovr Products API
  slug: ungovr-org-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-products-api-openapi.yml
- filename: ungovr-org-products-json-api-openapi.yml
  format: yaml
  label: UnGovr Products.json API
  slug: ungovr-org-products-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-products-json-api-openapi.yml
- filename: ungovr-org-request-api-openapi.yml
  format: yaml
  label: UnGovr Request API
  slug: ungovr-org-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-request-api-openapi.yml
- filename: ungovr-org-schema-api-openapi.yml
  format: yaml
  label: UnGovr Schema API
  slug: ungovr-org-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-schema-api-openapi.yml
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
  domain: ungovr.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb 13 23:45:41 2027 GMT
  host: ungovr.org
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
- cert_expires: Feb 13 23:45:41 2027 GMT
  host: www.ungovr.org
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
- cert_expires: Feb 13 23:45:41 2027 GMT
  host: data.ungovr.org
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UnGovr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UnGovr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UnGovr
provider_slug: ungovr-org
slug: ungovr-org-domain-security
source_filename: ungovr-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ungovr.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:45:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.ungovr.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:45:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.ungovr.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:45:41 2027 GMT\n  hsts: null\ndomains:\n- domain: ungovr.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ungovr-org/security/ungovr-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Non-Profit
- Civic Tech
- Open Data
- Transparency
---
