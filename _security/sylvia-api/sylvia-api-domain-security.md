---
api_specs:
- filename: sylvia-api-live-api-openapi.yml
  format: yaml
  label: Sylvia API Live API
  slug: sylvia-api-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-live-api-openapi.yml
- filename: sylvia-api-subreddits-api-openapi.yml
  format: yaml
  label: Sylvia API Subreddits API
  slug: sylvia-api-subreddits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-subreddits-api-openapi.yml
- filename: sylvia-api-users-api-openapi.yml
  format: yaml
  label: Sylvia API Users API
  slug: sylvia-api-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-users-api-openapi.yml
- filename: sylvia-api-account-api-openapi.yml
  format: yaml
  label: Sylvia API Account API
  slug: sylvia-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-account-api-openapi.yml
- filename: sylvia-api-billing-api-openapi.yml
  format: yaml
  label: Sylvia API Billing API
  slug: sylvia-api-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-billing-api-openapi.yml
- filename: sylvia-api-discovery-api-openapi.yml
  format: yaml
  label: Sylvia API Discovery API
  slug: sylvia-api-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-discovery-api-openapi.yml
- filename: sylvia-api-domains-api-openapi.yml
  format: yaml
  label: Sylvia API Domains API
  slug: sylvia-api-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-domains-api-openapi.yml
- filename: sylvia-api-health-api-openapi.yml
  format: yaml
  label: Sylvia API Health API
  slug: sylvia-api-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-health-api-openapi.yml
- filename: sylvia-api-keys-api-openapi.yml
  format: yaml
  label: Sylvia API Keys API
  slug: sylvia-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-keys-api-openapi.yml
- filename: sylvia-api-posts-comments-api-openapi.yml
  format: yaml
  label: Sylvia API Posts & Comments API
  slug: sylvia-api-posts-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-posts-comments-api-openapi.yml
- filename: sylvia-api-search-api-openapi.yml
  format: yaml
  label: Sylvia API Search API
  slug: sylvia-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-search-api-openapi.yml
- filename: sylvia-api-templates-api-openapi.yml
  format: yaml
  label: Sylvia API Templates API
  slug: sylvia-api-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-templates-api-openapi.yml
- filename: sylvia-api-comments-api-openapi.yml
  format: yaml
  label: Sylvia API Comments API
  slug: sylvia-api-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-comments-api-openapi.yml
- filename: sylvia-api-datasets-api-openapi.yml
  format: yaml
  label: Sylvia API Datasets API
  slug: sylvia-api-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-datasets-api-openapi.yml
- filename: sylvia-api-posts-api-openapi.yml
  format: yaml
  label: Sylvia API Posts API
  slug: sylvia-api-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-posts-api-openapi.yml
- filename: sylvia-api-usage-api-openapi.yml
  format: yaml
  label: Sylvia API Usage API
  slug: sylvia-api-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylvia-api/openapi/sylvia-api-usage-api-openapi.yml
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
  domain: sylvia-api.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 11:15:17 2027 GMT
  host: sylvia-api.com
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
- cert_expires: Feb  6 11:15:17 2027 GMT
  host: api.sylvia-api.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sylvia API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sylvia API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sylvia API
provider_slug: sylvia-api
slug: sylvia-api-domain-security
source_filename: sylvia-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sylvia-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:15:17 2027 GMT\n  hsts: false\n- host: api.sylvia-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:15:17 2027 GMT\n  hsts: null\ndomains:\n- domain: sylvia-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sylvia-api/security/sylvia-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Reddit
- Social
- Data
- Search
- Comments
- Research
- Content
- Datasets
- A2A
---
