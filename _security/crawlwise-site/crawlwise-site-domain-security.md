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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crawlwise.site
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 14:53:52 2027 GMT
  host: crawlwise.site
  hsts: true
  hsts_max_age: 31536000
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
name: Crawlwise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crawlwise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crawlwise
provider_slug: crawlwise-site
slug: crawlwise-site-domain-security
source_filename: crawlwise-site-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crawlwise.site\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:53:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crawlwise.site\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
