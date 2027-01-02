---
api_specs:
- filename: dataforseo-aioptimization-api-openapi.yml
  format: yaml
  label: DataForSEO AiOptimization API
  slug: dataforseo-aioptimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-aioptimization-api-openapi.yml
- filename: dataforseo-appendix-api-openapi.yml
  format: yaml
  label: DataForSEO Appendix API
  slug: dataforseo-appendix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-appendix-api-openapi.yml
- filename: dataforseo-backlinks-api-openapi.yml
  format: yaml
  label: DataForSEO Backlinks API
  slug: dataforseo-backlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-backlinks-api-openapi.yml
- filename: dataforseo-businessdata-api-openapi.yml
  format: yaml
  label: DataForSEO BusinessData API
  slug: dataforseo-businessdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-businessdata-api-openapi.yml
- filename: dataforseo-dataforseolabs-api-openapi.yml
  format: yaml
  label: DataForSEO DataforseoLabs API
  slug: dataforseo-dataforseolabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-dataforseolabs-api-openapi.yml
- filename: dataforseo-domainanalytics-api-openapi.yml
  format: yaml
  label: DataForSEO DomainAnalytics API
  slug: dataforseo-domainanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-domainanalytics-api-openapi.yml
- filename: dataforseo-keywordsdata-api-openapi.yml
  format: yaml
  label: DataForSEO KeywordsData API
  slug: dataforseo-keywordsdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-keywordsdata-api-openapi.yml
- filename: dataforseo-merchant-api-openapi.yml
  format: yaml
  label: DataForSEO Merchant API
  slug: dataforseo-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-merchant-api-openapi.yml
- filename: dataforseo-onpage-api-openapi.yml
  format: yaml
  label: DataForSEO OnPage API
  slug: dataforseo-onpage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-onpage-api-openapi.yml
- filename: dataforseo-serp-api-openapi.yml
  format: yaml
  label: DataForSEO Serp API
  slug: dataforseo-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-serp-api-openapi.yml
- filename: dataforseo-app-data-api-openapi.yml
  format: yaml
  label: DataForSEO App Data API
  slug: dataforseo-app-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-app-data-api-openapi.yml
- filename: dataforseo-content-analysis-api-openapi.yml
  format: yaml
  label: DataForSEO Content Analysis API
  slug: dataforseo-content-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataforseo/openapi/dataforseo-content-analysis-api-openapi.yml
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
  domain: dataforseo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 14 14:57:02 2027 GMT
  host: dataforseo.com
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
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: api.dataforseo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: sandbox.dataforseo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DataForSEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataForSEO, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DataForSEO
provider_slug: dataforseo
slug: dataforseo-domain-security
source_filename: dataforseo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dataforseo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:57:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dataforseo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: null\n- host: sandbox.dataforseo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dataforseo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dataforseo/security/dataforseo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- SERP
- Keywords
- Backlinks
- Domain Analytics
- On-Page SEO
- Competitor Research
- Search Engines
- Content Analysis
- E-Commerce
- App Store
- Business Data
- AI Optimization
- Social Media
---
