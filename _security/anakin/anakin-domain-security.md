---
api_specs:
- filename: anakin-agentic-search-api-openapi.yml
  format: yaml
  label: Anakin Agentic Search API
  slug: anakin-agentic-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-agentic-search-api-openapi.yml
- filename: anakin-ai-visibility-api-openapi.yml
  format: yaml
  label: Anakin AI Visibility API
  slug: anakin-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-ai-visibility-api-openapi.yml
- filename: anakin-browser-automation-api-openapi.yml
  format: yaml
  label: Anakin Browser Automation API
  slug: anakin-browser-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-browser-automation-api-openapi.yml
- filename: anakin-browser-sessions-api-openapi.yml
  format: yaml
  label: Anakin Browser Sessions API
  slug: anakin-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-browser-sessions-api-openapi.yml
- filename: anakin-crawl-api-openapi.yml
  format: yaml
  label: Anakin Crawl API
  slug: anakin-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-crawl-api-openapi.yml
- filename: anakin-map-api-openapi.yml
  format: yaml
  label: Anakin Map API
  slug: anakin-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-map-api-openapi.yml
- filename: anakin-monitoring-api-openapi.yml
  format: yaml
  label: Anakin Monitoring API
  slug: anakin-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-monitoring-api-openapi.yml
- filename: anakin-scrape-api-openapi.yml
  format: yaml
  label: Anakin Scrape API
  slug: anakin-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-scrape-api-openapi.yml
- filename: anakin-search-api-openapi.yml
  format: yaml
  label: Anakin Search API
  slug: anakin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-search-api-openapi.yml
- filename: anakin-wire-api-openapi.yml
  format: yaml
  label: Anakin Wire API
  slug: anakin-wire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-wire-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: anakin.io
  spf: true
hosts:
- cert_expires: Jun 24 00:17:31 2027 GMT
  host: anakin.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Anakin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anakin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Anakin
provider_slug: anakin
slug: anakin-domain-security
source_filename: anakin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anakin.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 00:17:31 2027 GMT\n  hsts: false\ndomains:\n- domain: anakin.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anakin/security/anakin-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Web Scraping
- Web Crawling
- Web Data
- AI Agents
- Search
- Browser Automation
- Y Combinator
---
