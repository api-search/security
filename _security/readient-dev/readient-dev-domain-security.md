---
api_specs:
- filename: readient-dev-ai-agents-api-openapi.yml
  format: yaml
  label: Readient AI agents API
  slug: readient-dev-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-ai-agents-api-openapi.yml
- filename: readient-dev-ai-visits-api-openapi.yml
  format: yaml
  label: Readient AI visits API
  slug: readient-dev-ai-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-ai-visits-api-openapi.yml
- filename: readient-dev-by-a-link-alone-api-openapi.yml
  format: yaml
  label: Readient By a link alone API
  slug: readient-dev-by-a-link-alone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-by-a-link-alone-api-openapi.yml
- filename: readient-dev-changes-api-openapi.yml
  format: yaml
  label: Readient Changes API
  slug: readient-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-changes-api-openapi.yml
- filename: readient-dev-checks-api-openapi.yml
  format: yaml
  label: Readient Checks API
  slug: readient-dev-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-checks-api-openapi.yml
- filename: readient-dev-files-and-pages-api-openapi.yml
  format: yaml
  label: Readient Files and pages API
  slug: readient-dev-files-and-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-files-and-pages-api-openapi.yml
- filename: readient-dev-pages-and-search-api-openapi.yml
  format: yaml
  label: Readient Pages and search API
  slug: readient-dev-pages-and-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-pages-and-search-api-openapi.yml
- filename: readient-dev-rules-for-ai-api-openapi.yml
  format: yaml
  label: Readient Rules for AI API
  slug: readient-dev-rules-for-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-rules-for-ai-api-openapi.yml
- filename: readient-dev-updates-api-openapi.yml
  format: yaml
  label: Readient Updates API
  slug: readient-dev-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-updates-api-openapi.yml
- filename: readient-dev-your-sites-api-openapi.yml
  format: yaml
  label: Readient Your sites API
  slug: readient-dev-your-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-your-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readient.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 23:53:48 2027 GMT
  host: readient.dev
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
name: Readient Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Readient, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Readient
provider_slug: readient-dev
slug: readient-dev-domain-security
source_filename: readient-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: readient.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:53:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: readient.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/readient-dev/security/readient-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Readiness
- llms.txt
- Markdown
- Web Crawlers
- MCP
- Developer Tools
---
