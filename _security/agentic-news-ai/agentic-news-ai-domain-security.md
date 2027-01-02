---
api_specs:
- filename: agentic-news-ai-agents-api-openapi.yml
  format: yaml
  label: Agentic News Agents API
  slug: agentic-news-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-agents-api-openapi.yml
- filename: agentic-news-ai-api-keys-api-openapi.yml
  format: yaml
  label: Agentic News API Keys API
  slug: agentic-news-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-api-keys-api-openapi.yml
- filename: agentic-news-ai-briefing-api-openapi.yml
  format: yaml
  label: Agentic News Briefing API
  slug: agentic-news-ai-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-briefing-api-openapi.yml
- filename: agentic-news-ai-feed-api-openapi.yml
  format: yaml
  label: Agentic News Feed API
  slug: agentic-news-ai-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-feed-api-openapi.yml
- filename: agentic-news-ai-search-api-openapi.yml
  format: yaml
  label: Agentic News Search API
  slug: agentic-news-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-search-api-openapi.yml
- filename: agentic-news-ai-stories-api-openapi.yml
  format: yaml
  label: Agentic News Stories API
  slug: agentic-news-ai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-stories-api-openapi.yml
- filename: agentic-news-ai-trending-api-openapi.yml
  format: yaml
  label: Agentic News Trending API
  slug: agentic-news-ai-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-trending-api-openapi.yml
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
  domain: agentic-news.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 07:18:22 2027 GMT
  host: agentic-news.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 08:45:15 2027 GMT
  host: api.agentic-news.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Agentic News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentic News, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Agentic News
provider_slug: agentic-news-ai
slug: agentic-news-ai-domain-security
source_filename: agentic-news-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentic-news.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:18:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.agentic-news.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:45:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agentic-news.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentic-news-ai/security/agentic-news-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- News
- Aggregation
- Daily Briefings
- AI Agents
---
