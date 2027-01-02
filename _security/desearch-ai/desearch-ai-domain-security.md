---
api_specs:
- filename: desearch-ai-ai-search-api-openapi.yml
  format: yaml
  label: desearch-ai AI Search API
  slug: desearch-ai-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-ai-search-api-openapi.yml
- filename: desearch-ai-company-search-api-openapi.yml
  format: yaml
  label: desearch-ai Company Search API
  slug: desearch-ai-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-company-search-api-openapi.yml
- filename: desearch-ai-facebook-search-api-openapi.yml
  format: yaml
  label: desearch-ai Facebook Search API
  slug: desearch-ai-facebook-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-facebook-search-api-openapi.yml
- filename: desearch-ai-instagram-search-api-openapi.yml
  format: yaml
  label: desearch-ai Instagram Search API
  slug: desearch-ai-instagram-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-instagram-search-api-openapi.yml
- filename: desearch-ai-network-stats-api-openapi.yml
  format: yaml
  label: desearch-ai Network Stats API
  slug: desearch-ai-network-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-network-stats-api-openapi.yml
- filename: desearch-ai-people-search-api-openapi.yml
  format: yaml
  label: desearch-ai People Search API
  slug: desearch-ai-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-people-search-api-openapi.yml
- filename: desearch-ai-search-api-openapi.yml
  format: yaml
  label: desearch-ai Search API
  slug: desearch-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-search-api-openapi.yml
- filename: desearch-ai-tiktok-search-api-openapi.yml
  format: yaml
  label: desearch-ai TikTok Search API
  slug: desearch-ai-tiktok-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-tiktok-search-api-openapi.yml
- filename: desearch-ai-web-search-api-openapi.yml
  format: yaml
  label: desearch-ai Web Search API
  slug: desearch-ai-web-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-web-search-api-openapi.yml
- filename: desearch-ai-x-search-api-openapi.yml
  format: yaml
  label: desearch-ai X Search API
  slug: desearch-ai-x-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desearch-ai/openapi/desearch-ai-x-search-api-openapi.yml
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
  domain: desearch.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 18:40:30 2027 GMT
  host: desearch.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 15:28:24 2027 GMT
  host: www.desearch.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 06:54:33 2027 GMT
  host: api.desearch.ai
  hsts: false
  https: true
  https_record:
    alpn:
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
name: desearch-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for desearch-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: desearch-ai
provider_slug: desearch-ai
slug: desearch-ai-domain-security
source_filename: desearch-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: desearch.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:40:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.desearch.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:28:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.desearch.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:54:33 2027 GMT\n  hsts: false\ndomains:\n- domain: desearch.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/desearch-ai/security/desearch-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Search
- Web
- Bittensor
- Company
---
