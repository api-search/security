---
api_specs:
- filename: snoopscan-com-company-api-openapi.yml
  format: yaml
  label: snoopscan-com Company API
  slug: snoopscan-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-company-api-openapi.yml
- filename: snoopscan-com-crawl-api-openapi.yml
  format: yaml
  label: snoopscan-com Crawl API
  slug: snoopscan-com-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-crawl-api-openapi.yml
- filename: snoopscan-com-domain-api-openapi.yml
  format: yaml
  label: snoopscan-com Domain API
  slug: snoopscan-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-domain-api-openapi.yml
- filename: snoopscan-com-extract-api-openapi.yml
  format: yaml
  label: snoopscan-com Extract API
  slug: snoopscan-com-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-extract-api-openapi.yml
- filename: snoopscan-com-fetch-api-openapi.yml
  format: yaml
  label: snoopscan-com Fetch API
  slug: snoopscan-com-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-fetch-api-openapi.yml
- filename: snoopscan-com-leads-api-openapi.yml
  format: yaml
  label: snoopscan-com Leads API
  slug: snoopscan-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-leads-api-openapi.yml
- filename: snoopscan-com-mentions-api-openapi.yml
  format: yaml
  label: snoopscan-com Mentions API
  slug: snoopscan-com-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-mentions-api-openapi.yml
- filename: snoopscan-com-monitor-api-openapi.yml
  format: yaml
  label: snoopscan-com Monitor API
  slug: snoopscan-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-monitor-api-openapi.yml
- filename: snoopscan-com-parse-api-openapi.yml
  format: yaml
  label: snoopscan-com Parse API
  slug: snoopscan-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-parse-api-openapi.yml
- filename: snoopscan-com-places-api-openapi.yml
  format: yaml
  label: snoopscan-com Places API
  slug: snoopscan-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-places-api-openapi.yml
- filename: snoopscan-com-platforms-api-openapi.yml
  format: yaml
  label: snoopscan-com Platforms API
  slug: snoopscan-com-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-platforms-api-openapi.yml
- filename: snoopscan-com-scrape-api-openapi.yml
  format: yaml
  label: snoopscan-com Scrape API
  slug: snoopscan-com-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-scrape-api-openapi.yml
- filename: snoopscan-com-serp-api-openapi.yml
  format: yaml
  label: snoopscan-com Serp API
  slug: snoopscan-com-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-serp-api-openapi.yml
- filename: snoopscan-com-social-api-openapi.yml
  format: yaml
  label: snoopscan-com Social API
  slug: snoopscan-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-social-api-openapi.yml
- filename: snoopscan-com-source-api-openapi.yml
  format: yaml
  label: snoopscan-com Source API
  slug: snoopscan-com-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-source-api-openapi.yml
- filename: snoopscan-com-templates-api-openapi.yml
  format: yaml
  label: snoopscan-com Templates API
  slug: snoopscan-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snoopscan-com/openapi/snoopscan-com-templates-api-openapi.yml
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
  domain: snoopscan.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 22:58:22 2027 GMT
  host: snoopscan.com
  hsts: true
  hsts_max_age: 15768000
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
- cert_expires: Feb 10 17:52:54 2027 GMT
  host: api.snoopscan.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: snoopscan-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for snoopscan-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: snoopscan-com
provider_slug: snoopscan-com
slug: snoopscan-com-domain-security
source_filename: snoopscan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snoopscan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:58:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.snoopscan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:52:54 2027 GMT\n  hsts: null\ndomains:\n- domain: snoopscan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snoopscan-com/security/snoopscan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Scraping
- AI Agents
- MCP
- Data Extraction
---
