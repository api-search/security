---
api_specs:
- filename: aligned-news-bundles-api-openapi.yml
  format: yaml
  label: Aligned News Bundles API
  slug: aligned-news-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aligned-news/openapi/aligned-news-bundles-api-openapi.yml
- filename: aligned-news-news-feed-api-openapi.yml
  format: yaml
  label: Aligned News Feed API
  slug: aligned-news-news-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aligned-news/openapi/aligned-news-news-feed-api-openapi.yml
- filename: aligned-news-reports-api-openapi.yml
  format: yaml
  label: Aligned News Reports API
  slug: aligned-news-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aligned-news/openapi/aligned-news-reports-api-openapi.yml
- filename: aligned-news-search-api-openapi.yml
  format: yaml
  label: Aligned News Search API
  slug: aligned-news-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aligned-news/openapi/aligned-news-search-api-openapi.yml
- filename: aligned-news-sections-api-openapi.yml
  format: yaml
  label: Aligned News Sections API
  slug: aligned-news-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aligned-news/openapi/aligned-news-sections-api-openapi.yml
- filename: aligned-news-signals-api-openapi.yml
  format: yaml
  label: Aligned News Signals API
  slug: aligned-news-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aligned-news/openapi/aligned-news-signals-api-openapi.yml
- filename: aligned-news-stories-api-openapi.yml
  format: yaml
  label: Aligned News Stories API
  slug: aligned-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aligned-news/openapi/aligned-news-stories-api-openapi.yml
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
  domain: alignednews.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 17:19:09 2027 GMT
  host: alignednews.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aligned News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aligned News, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aligned News
provider_slug: aligned-news
slug: aligned-news-domain-security
source_filename: aligned-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alignednews.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:19:09 2027 GMT\n  hsts: false\ndomains:\n- domain: alignednews.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aligned-news/security/aligned-news-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- News
- MCP
- Signals
- Newsletters
- Media
---
