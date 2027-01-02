---
api_specs:
- filename: philadelphia-inquirer-feeds-api-openapi.yml
  format: yaml
  label: The Philadelphia Inquirer Feeds API
  slug: philadelphia-inquirer-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/philadelphia-inquirer/openapi/philadelphia-inquirer-feeds-api-openapi.yml
- filename: philadelphia-inquirer-health-api-openapi.yml
  format: yaml
  label: The Philadelphia Inquirer Health API
  slug: philadelphia-inquirer-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/philadelphia-inquirer/openapi/philadelphia-inquirer-health-api-openapi.yml
- filename: philadelphia-inquirer-mcp-api-openapi.yml
  format: yaml
  label: The Philadelphia Inquirer MCP API
  slug: philadelphia-inquirer-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/philadelphia-inquirer/openapi/philadelphia-inquirer-mcp-api-openapi.yml
- filename: philadelphia-inquirer-sitemaps-api-openapi.yml
  format: yaml
  label: The Philadelphia Inquirer Sitemaps API
  slug: philadelphia-inquirer-sitemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/philadelphia-inquirer/openapi/philadelphia-inquirer-sitemaps-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inquirer.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 11 04:48:29 2027 GMT
  host: www.inquirer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Philadelphia Inquirer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Philadelphia Inquirer, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Philadelphia Inquirer
provider_slug: philadelphia-inquirer
slug: philadelphia-inquirer-domain-security
source_filename: philadelphia-inquirer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inquirer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:48:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: inquirer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/philadelphia-inquirer/security/philadelphia-inquirer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- News Media
- Newspaper
- Journalism
- Philadelphia
- Pennsylvania
- Local News
- RSS
- Sitemap
- Arc Publishing
- MCP
---
