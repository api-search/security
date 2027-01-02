---
api_specs:
- filename: fixmyplant-io-account-api-openapi.yml
  format: yaml
  label: FixMyPlant Account API
  slug: fixmyplant-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-account-api-openapi.yml
- filename: fixmyplant-io-actions-api-openapi.yml
  format: yaml
  label: FixMyPlant Actions API
  slug: fixmyplant-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-actions-api-openapi.yml
- filename: fixmyplant-io-agent-api-api-openapi.yml
  format: yaml
  label: FixMyPlant Agent API
  slug: fixmyplant-io-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-agent-api-api-openapi.yml
- filename: fixmyplant-io-mcp-api-openapi.yml
  format: yaml
  label: FixMyPlant MCP API
  slug: fixmyplant-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-mcp-api-openapi.yml
- filename: fixmyplant-io-pricing-api-openapi.yml
  format: yaml
  label: FixMyPlant Pricing API
  slug: fixmyplant-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-pricing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fixmyplant.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 18:32:21 2027 GMT
  host: fixmyplant.io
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
name: FixMyPlant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FixMyPlant, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FixMyPlant
provider_slug: fixmyplant-io
slug: fixmyplant-io-domain-security
source_filename: fixmyplant-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fixmyplant.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:32:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fixmyplant.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fixmyplant-io/security/fixmyplant-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Plants
- Gardening
- Plant Identification
- Pet Safety
- Artificial Intelligence
- MCP
- Consumer App
---
