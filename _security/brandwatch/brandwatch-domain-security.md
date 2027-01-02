---
api_specs:
- filename: brandwatch-client-api-openapi.yml
  format: yaml
  label: Brandwatch Client API
  slug: brandwatch-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandwatch/openapi/brandwatch-client-api-openapi.yml
- filename: brandwatch-data-api-openapi.yml
  format: yaml
  label: Brandwatch Data API
  slug: brandwatch-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandwatch/openapi/brandwatch-data-api-openapi.yml
- filename: brandwatch-me-api-openapi.yml
  format: yaml
  label: Brandwatch Me API
  slug: brandwatch-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandwatch/openapi/brandwatch-me-api-openapi.yml
- filename: brandwatch-project-api-openapi.yml
  format: yaml
  label: Brandwatch Project API
  slug: brandwatch-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandwatch/openapi/brandwatch-project-api-openapi.yml
- filename: brandwatch-projects-api-openapi.yml
  format: yaml
  label: Brandwatch Projects API
  slug: brandwatch-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandwatch/openapi/brandwatch-projects-api-openapi.yml
- filename: brandwatch-user-api-openapi.yml
  format: yaml
  label: Brandwatch User API
  slug: brandwatch-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandwatch/openapi/brandwatch-user-api-openapi.yml
- filename: brandwatch-oauth-api-openapi.yml
  format: yaml
  label: Brandwatch OAUTH API
  slug: brandwatch-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandwatch/openapi/brandwatch-oauth-api-openapi.yml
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
  domain: brandwatch.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - miro
hosts:
- cert_expires: Feb  6 11:03:24 2027 GMT
  host: www.brandwatch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 13:19:28 2027 GMT
  host: developers.brandwatch.com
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
- cert_expires: Mar  1 05:01:28 2027 GMT
  host: api.brandwatch.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brandwatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brandwatch, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Brandwatch
provider_slug: brandwatch
slug: brandwatch-domain-security
source_filename: brandwatch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brandwatch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:03:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.brandwatch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:19:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.brandwatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:01:28 2027 GMT\n  hsts: null\ndomains:\n- domain: brandwatch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n\
  \  - google\n  - hubspot\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandwatch/security/brandwatch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Social Media
- Social Media Monitoring
- Consumer Intelligence
- Brand Management
- Sentiment Analysis
---
