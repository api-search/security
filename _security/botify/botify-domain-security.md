---
api_specs:
- filename: botify-analysis-api-openapi.yml
  format: yaml
  label: Botify Analysis API
  slug: botify-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-analysis-api-openapi.yml
- filename: botify-collections-api-openapi.yml
  format: yaml
  label: Botify Collections API
  slug: botify-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-collections-api-openapi.yml
- filename: botify-job-api-openapi.yml
  format: yaml
  label: Botify Job API
  slug: botify-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-job-api-openapi.yml
- filename: botify-keywordsgroups-api-openapi.yml
  format: yaml
  label: Botify Keywords Groups API
  slug: botify-keywordsgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-keywordsgroups-api-openapi.yml
- filename: botify-project-api-openapi.yml
  format: yaml
  label: Botify Project API
  slug: botify-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-project-api-openapi.yml
- filename: botify-projectquery-api-openapi.yml
  format: yaml
  label: Botify Project Query API
  slug: botify-projectquery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-projectquery-api-openapi.yml
- filename: botify-user-api-openapi.yml
  format: yaml
  label: Botify User API
  slug: botify-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-user-api-openapi.yml
- filename: botify-data-source-api-openapi.yml
  format: yaml
  label: Botify Data Source API
  slug: botify-data-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botify/openapi/botify-data-source-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:security@botify.com"
  - 0 issue "amazon.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: botify.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Mar  3 13:45:51 2027 GMT
  host: www.botify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 19:12:00 2027 GMT
  host: mcp.botify.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 10:28:11 2027 GMT
  host: developers.botify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: Botify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Botify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Botify
provider_slug: botify
slug: botify-domain-security
source_filename: botify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.botify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:45:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.botify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:12:00 2027 GMT\n  hsts: null\n- host: developers.botify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:28:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: botify.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0\
  \ iodef \"mailto:security@botify.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/botify/security/botify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- Organic search
- Web Crawling
- Log Analysis
- Search Console
- Marketing Analytics
- AI Search
- Data Export
- MCP
- Agent-Native
---
