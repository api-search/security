---
api_specs:
- filename: actian-access-tokens-api-openapi.yml
  format: yaml
  label: Actian Corporation Access Tokens API
  slug: actian-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-access-tokens-api-openapi.yml
- filename: actian-admin-user-api-openapi.yml
  format: yaml
  label: Actian Corporation Admin User API
  slug: actian-admin-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-admin-user-api-openapi.yml
- filename: actian-collections-api-openapi.yml
  format: yaml
  label: Actian Corporation Collections API
  slug: actian-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-collections-api-openapi.yml
- filename: actian-count-api-openapi.yml
  format: yaml
  label: Actian Corporation Count API
  slug: actian-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-count-api-openapi.yml
- filename: actian-filters-api-openapi.yml
  format: yaml
  label: Actian Corporation Filters API
  slug: actian-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-filters-api-openapi.yml
- filename: actian-points-api-openapi.yml
  format: yaml
  label: Actian Corporation Points API
  slug: actian-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-points-api-openapi.yml
- filename: actian-scroll-api-openapi.yml
  format: yaml
  label: Actian Corporation Scroll API
  slug: actian-scroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-scroll-api-openapi.yml
- filename: actian-search-api-openapi.yml
  format: yaml
  label: Actian Corporation Search API
  slug: actian-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actian/openapi/actian-search-api-openapi.yml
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
  domain: actian.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 01:02:35 2027 GMT
  host: actian.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 01:01:30 2027 GMT
  host: www.actian.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.vectorai.actian.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Actian Corporation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Actian Corporation, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Actian Corporation
provider_slug: actian
slug: actian-domain-security
source_filename: actian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: actian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:02:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.actian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vectorai.actian.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: actian.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/actian/security/actian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Integration
- Analytics
- Artificial Intelligence
- Enterprise
---
