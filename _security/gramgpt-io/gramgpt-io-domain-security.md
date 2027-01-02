---
api_specs:
- filename: gramgpt-io-accounts-api-openapi.yml
  format: yaml
  label: GramGPT Accounts API
  slug: gramgpt-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-accounts-api-openapi.yml
- filename: gramgpt-io-blacklists-api-openapi.yml
  format: yaml
  label: GramGPT Blacklists API
  slug: gramgpt-io-blacklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-blacklists-api-openapi.yml
- filename: gramgpt-io-history-api-openapi.yml
  format: yaml
  label: GramGPT History API
  slug: gramgpt-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-history-api-openapi.yml
- filename: gramgpt-io-marketplace-api-openapi.yml
  format: yaml
  label: GramGPT Marketplace API
  slug: gramgpt-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-marketplace-api-openapi.yml
- filename: gramgpt-io-me-api-openapi.yml
  format: yaml
  label: GramGPT Me API
  slug: gramgpt-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-me-api-openapi.yml
- filename: gramgpt-io-media-api-openapi.yml
  format: yaml
  label: GramGPT Media API
  slug: gramgpt-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-media-api-openapi.yml
- filename: gramgpt-io-meta-api-openapi.yml
  format: yaml
  label: GramGPT Meta API
  slug: gramgpt-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-meta-api-openapi.yml
- filename: gramgpt-io-parsing-api-openapi.yml
  format: yaml
  label: GramGPT Parsing API
  slug: gramgpt-io-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-parsing-api-openapi.yml
- filename: gramgpt-io-photos-api-openapi.yml
  format: yaml
  label: GramGPT Photos API
  slug: gramgpt-io-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-photos-api-openapi.yml
- filename: gramgpt-io-prompts-api-openapi.yml
  format: yaml
  label: GramGPT Prompts API
  slug: gramgpt-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-prompts-api-openapi.yml
- filename: gramgpt-io-proxies-api-openapi.yml
  format: yaml
  label: GramGPT Proxies API
  slug: gramgpt-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-proxies-api-openapi.yml
- filename: gramgpt-io-reminder-templates-api-openapi.yml
  format: yaml
  label: GramGPT Reminder Templates API
  slug: gramgpt-io-reminder-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-reminder-templates-api-openapi.yml
- filename: gramgpt-io-stats-api-openapi.yml
  format: yaml
  label: GramGPT Stats API
  slug: gramgpt-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-stats-api-openapi.yml
- filename: gramgpt-io-tasks-api-openapi.yml
  format: yaml
  label: GramGPT Tasks API
  slug: gramgpt-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tasks-api-openapi.yml
- filename: gramgpt-io-tools-api-openapi.yml
  format: yaml
  label: GramGPT Tools API
  slug: gramgpt-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tools-api-openapi.yml
- filename: gramgpt-io-webhooks-api-openapi.yml
  format: yaml
  label: GramGPT Webhooks API
  slug: gramgpt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gramgpt.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 11:01:19 2027 GMT
  host: gramgpt.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GramGPT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GramGPT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GramGPT
provider_slug: gramgpt-io
slug: gramgpt-io-domain-security
source_filename: gramgpt-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gramgpt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:01:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gramgpt.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gramgpt-io/security/gramgpt-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telegram
- Social Media Automation
- Marketing Automation
- Artificial Intelligence
- MCP
- Messaging
---
