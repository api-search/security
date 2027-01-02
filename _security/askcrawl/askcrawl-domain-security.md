---
api_specs:
- filename: askcrawl-account-api-openapi.yml
  format: yaml
  label: AskCrawl Account API
  slug: askcrawl-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-account-api-openapi.yml
- filename: askcrawl-answers-api-openapi.yml
  format: yaml
  label: AskCrawl Answers API
  slug: askcrawl-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-answers-api-openapi.yml
- filename: askcrawl-catalog-api-openapi.yml
  format: yaml
  label: AskCrawl Catalog API
  slug: askcrawl-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-catalog-api-openapi.yml
- filename: askcrawl-jobs-api-openapi.yml
  format: yaml
  label: AskCrawl Jobs API
  slug: askcrawl-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-jobs-api-openapi.yml
- filename: askcrawl-posts-api-openapi.yml
  format: yaml
  label: AskCrawl Posts API
  slug: askcrawl-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-posts-api-openapi.yml
- filename: askcrawl-products-api-openapi.yml
  format: yaml
  label: AskCrawl Products API
  slug: askcrawl-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-products-api-openapi.yml
- filename: askcrawl-questions-api-openapi.yml
  format: yaml
  label: AskCrawl Questions API
  slug: askcrawl-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-questions-api-openapi.yml
- filename: askcrawl-reports-api-openapi.yml
  format: yaml
  label: AskCrawl Reports API
  slug: askcrawl-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-reports-api-openapi.yml
- filename: askcrawl-serp-api-openapi.yml
  format: yaml
  label: AskCrawl Serp API
  slug: askcrawl-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-serp-api-openapi.yml
- filename: askcrawl-sites-api-openapi.yml
  format: yaml
  label: AskCrawl Sites API
  slug: askcrawl-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-sites-api-openapi.yml
- filename: askcrawl-status-api-openapi.yml
  format: yaml
  label: AskCrawl Status API
  slug: askcrawl-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-status-api-openapi.yml
- filename: askcrawl-web-api-openapi.yml
  format: yaml
  label: AskCrawl Web API
  slug: askcrawl-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-web-api-openapi.yml
- filename: askcrawl-webhooks-api-openapi.yml
  format: yaml
  label: AskCrawl Webhooks API
  slug: askcrawl-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askcrawl/openapi/askcrawl-webhooks-api-openapi.yml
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
  domain: askcrawl.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 18:07:27 2027 GMT
  host: www.askcrawl.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 15:41:32 2027 GMT
  host: api.askcrawl.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AskCrawl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AskCrawl, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AskCrawl
provider_slug: askcrawl
slug: askcrawl-domain-security
source_filename: askcrawl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.askcrawl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:07:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.askcrawl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:41:32 2027 GMT\n  hsts: null\ndomains:\n- domain: askcrawl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askcrawl/security/askcrawl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Answers
- Data API
- Search
- Developer Tools
- Citations
---
