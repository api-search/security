---
api_specs:
- filename: writesonic-business-api-api-openapi.yml
  format: yaml
  label: Writesonic Business API
  slug: writesonic-business-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-business-api-api-openapi.yml
- filename: writesonic-business-api-openapi.yml
  format: yaml
  label: Writesonic Business API
  slug: writesonic-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-business-api-openapi.yml
- filename: writesonic-content-refresh-export-api-openapi.yml
  format: yaml
  label: Writesonic Content Refresh Export API
  slug: writesonic-content-refresh-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-content-refresh-export-api-openapi.yml
- filename: writesonic-generic-api-openapi.yml
  format: yaml
  label: Writesonic Generic API
  slug: writesonic-generic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-generic-api-openapi.yml
- filename: writesonic-geo-presence-export-api-openapi.yml
  format: yaml
  label: Writesonic Geo Presence Export API
  slug: writesonic-geo-presence-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-geo-presence-export-api-openapi.yml
- filename: writesonic-reports-api-openapi.yml
  format: yaml
  label: Writesonic Reports API
  slug: writesonic-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-reports-api-openapi.yml
- filename: writesonic-seo-auditor-export-api-openapi.yml
  format: yaml
  label: Writesonic SEO Auditor Export API
  slug: writesonic-seo-auditor-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-seo-auditor-export-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: writesonic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  3 01:41:25 2027 GMT
  host: writesonic.com
  hsts: true
  hsts_max_age: 63072000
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
name: Writesonic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Writesonic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Writesonic
provider_slug: writesonic
slug: writesonic-domain-security
source_filename: writesonic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: writesonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:41:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: writesonic.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/writesonic/security/writesonic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Generative Engine Optimization
- SEO
- Content Generation
- Marketing
- MCP
- AI Agents
---
