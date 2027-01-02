---
api_specs:
- filename: webscrapermcp-com-feedback-api-openapi.yml
  format: yaml
  label: Web Scraper MCP Feedback API
  slug: webscrapermcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webscrapermcp-com/openapi/webscrapermcp-com-feedback-api-openapi.yml
- filename: webscrapermcp-com-web-api-openapi.yml
  format: yaml
  label: Web Scraper MCP Web API
  slug: webscrapermcp-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webscrapermcp-com/openapi/webscrapermcp-com-web-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: webscrapermcp.com
  spf: true
hosts:
- cert_expires: Mar  4 01:07:30 2027 GMT
  host: webscrapermcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Web Scraper MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Web Scraper MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Web Scraper MCP
provider_slug: webscrapermcp-com
slug: webscrapermcp-com-domain-security
source_filename: webscrapermcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webscrapermcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:07:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: webscrapermcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webscrapermcp-com/security/webscrapermcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web Scraping
- MCP
- Artificial Intelligence
---
