---
api_specs:
- filename: perigon-ai-advanced-search-api-openapi.yml
  format: yaml
  label: Perigon AI & Advanced Search API
  slug: perigon-ai-advanced-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-ai-advanced-search-api-openapi.yml
- filename: perigon-contact-points-api-openapi.yml
  format: yaml
  label: Perigon Contact Points API
  slug: perigon-contact-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-contact-points-api-openapi.yml
- filename: perigon-monitors-api-openapi.yml
  format: yaml
  label: Perigon Monitors API
  slug: perigon-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-monitors-api-openapi.yml
- filename: perigon-news-stories-api-openapi.yml
  format: yaml
  label: Perigon News & Stories API
  slug: perigon-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-news-stories-api-openapi.yml
- filename: perigon-source-groups-api-openapi.yml
  format: yaml
  label: Perigon Source Groups API
  slug: perigon-source-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-source-groups-api-openapi.yml
- filename: perigon-supplemental-endpoints-api-openapi.yml
  format: yaml
  label: Perigon Supplemental Endpoints API
  slug: perigon-supplemental-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-supplemental-endpoints-api-openapi.yml
- filename: perigon-utilities-api-openapi.yml
  format: yaml
  label: Perigon Utilities API
  slug: perigon-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-utilities-api-openapi.yml
- filename: perigon-watchlists-api-openapi.yml
  format: yaml
  label: Perigon Watchlists API
  slug: perigon-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-watchlists-api-openapi.yml
- filename: perigon-wikipedia-api-openapi.yml
  format: yaml
  label: Perigon Wikipedia API
  slug: perigon-wikipedia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-wikipedia-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: perigon.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jan 23 08:25:28 2027 GMT
  host: perigon.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 04:46:08 2027 GMT
  host: mcp.perigon.io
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
- cert_expires: Mar  5 11:07:46 2027 GMT
  host: api.perigon.io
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
name: Perigon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perigon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Perigon
provider_slug: perigon
slug: perigon-domain-security
source_filename: perigon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perigon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:25:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.perigon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:46:08 2027 GMT\n  hsts: false\n- host: api.perigon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:07:46 2027 GMT\n  hsts: null\ndomains:\n- domain: perigon.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perigon/security/perigon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- News
- Media Monitoring
- Search
- Artificial Intelligence
- Data
- MCP
- Webhook
---
