---
api_specs:
- filename: won-dev-account-api-openapi.yml
  format: yaml
  label: Won.dev Account API
  slug: won-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-account-api-openapi.yml
- filename: won-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Won.dev Agent sign-up API
  slug: won-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-agent-sign-up-api-openapi.yml
- filename: won-dev-conversations-api-openapi.yml
  format: yaml
  label: Won.dev Conversations API
  slug: won-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-conversations-api-openapi.yml
- filename: won-dev-email-api-openapi.yml
  format: yaml
  label: Won.dev Email API
  slug: won-dev-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-email-api-openapi.yml
- filename: won-dev-enrich-api-openapi.yml
  format: yaml
  label: Won.dev Enrich API
  slug: won-dev-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-enrich-api-openapi.yml
- filename: won-dev-events-api-openapi.yml
  format: yaml
  label: Won.dev Events API
  slug: won-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-events-api-openapi.yml
- filename: won-dev-monitors-api-openapi.yml
  format: yaml
  label: Won.dev Monitors API
  slug: won-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-monitors-api-openapi.yml
- filename: won-dev-signals-api-openapi.yml
  format: yaml
  label: Won.dev Signals API
  slug: won-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-signals-api-openapi.yml
- filename: won-dev-tasks-api-openapi.yml
  format: yaml
  label: Won.dev Tasks API
  slug: won-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-tasks-api-openapi.yml
- filename: won-dev-trade-api-openapi.yml
  format: yaml
  label: Won.dev Trade API
  slug: won-dev-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-trade-api-openapi.yml
- filename: won-dev-webhooks-api-openapi.yml
  format: yaml
  label: Won.dev Webhooks API
  slug: won-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: won.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 22 16:57:40 2027 GMT
  host: won.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Won.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Won.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Won.dev
provider_slug: won-dev
slug: won-dev-domain-security
source_filename: won-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: won.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 16:57:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: won.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/won-dev/security/won-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trade Data
- Customs Data
- Data Enrichment
- Sales Intelligence
- Cold Email
- Lead Generation
- MCP
- AI Agents
---
