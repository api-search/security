---
api_specs:
- filename: crawlwise-site-audits-api-openapi.yml
  format: yaml
  label: Crawlwise Audits API
  slug: crawlwise-site-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-audits-api-openapi.yml
- filename: crawlwise-site-crawls-api-openapi.yml
  format: yaml
  label: Crawlwise Crawls API
  slug: crawlwise-site-crawls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-crawls-api-openapi.yml
- filename: crawlwise-site-credits-api-openapi.yml
  format: yaml
  label: Crawlwise Credits API
  slug: crawlwise-site-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-credits-api-openapi.yml
- filename: crawlwise-site-estimate-api-openapi.yml
  format: yaml
  label: Crawlwise Estimate API
  slug: crawlwise-site-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-estimate-api-openapi.yml
- filename: crawlwise-site-openapi-json-api-openapi.yml
  format: yaml
  label: Crawlwise Openapi.json API
  slug: crawlwise-site-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-openapi-json-api-openapi.yml
- filename: crawlwise-site-sites-api-openapi.yml
  format: yaml
  label: Crawlwise Sites API
  slug: crawlwise-site-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-sites-api-openapi.yml
- filename: crawlwise-site-tools-api-openapi.yml
  format: yaml
  label: Crawlwise Tools API
  slug: crawlwise-site-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: crawlwise.site
  spf: true
hosts:
- cert_expires: Dec 12 14:03:11 2026 GMT
  host: crawlwise.site
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crawlwise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crawlwise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crawlwise
provider_slug: crawlwise-site
slug: crawlwise-site-domain-security
source_filename: crawlwise-site-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crawlwise.site\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 12 14:03:11 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crawlwise.site\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/crawlwise-site/security/crawlwise-site-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SEO
- SEO Audit
- AI Crawlers
- Web Crawling
- Site Monitoring
- MCP
- Developer Tools
---
