---
api_specs:
- filename: shortimize-com-account-management-api-openapi.yml
  format: yaml
  label: Shortimize Account Management API
  slug: shortimize-com-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-account-management-api-openapi.yml
- filename: shortimize-com-authentication-api-openapi.yml
  format: yaml
  label: Shortimize Authentication API
  slug: shortimize-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-authentication-api-openapi.yml
- filename: shortimize-com-collection-management-api-openapi.yml
  format: yaml
  label: Shortimize Collection Management API
  slug: shortimize-com-collection-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-collection-management-api-openapi.yml
- filename: shortimize-com-data-operations-api-openapi.yml
  format: yaml
  label: Shortimize Data Operations API
  slug: shortimize-com-data-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-data-operations-api-openapi.yml
- filename: shortimize-com-integration-api-openapi.yml
  format: yaml
  label: Shortimize Integration API
  slug: shortimize-com-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-integration-api-openapi.yml
- filename: shortimize-com-organisation-management-api-openapi.yml
  format: yaml
  label: Shortimize Organisation Management API
  slug: shortimize-com-organisation-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-organisation-management-api-openapi.yml
- filename: shortimize-com-statistics-api-openapi.yml
  format: yaml
  label: Shortimize Statistics API
  slug: shortimize-com-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-statistics-api-openapi.yml
- filename: shortimize-com-video-management-api-openapi.yml
  format: yaml
  label: Shortimize Video Management API
  slug: shortimize-com-video-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-video-management-api-openapi.yml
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
  domain: shortimize.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 06:29:15 2027 GMT
  host: www.shortimize.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 13:32:00 2027 GMT
  host: docs.shortimize.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 23 11:01:50 2027 GMT
  host: api.shortimize.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shortimize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shortimize, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shortimize
provider_slug: shortimize-com
slug: shortimize-com-domain-security
source_filename: shortimize-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shortimize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:29:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.shortimize.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:32:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.shortimize.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 11:01:50 2027 GMT\n  hsts: null\ndomains:\n- domain: shortimize.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shortimize-com/security/shortimize-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video Analytics
- Marketing
- Social Media
- Software-as-a-Service
- Dashboards
---
