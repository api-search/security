---
api_specs:
- filename: pinin-ai-account-api-openapi.yml
  format: yaml
  label: Pinin Account API
  slug: pinin-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-account-api-openapi.yml
- filename: pinin-ai-health-api-openapi.yml
  format: yaml
  label: Pinin Health API
  slug: pinin-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-health-api-openapi.yml
- filename: pinin-ai-keys-api-openapi.yml
  format: yaml
  label: Pinin Keys API
  slug: pinin-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-keys-api-openapi.yml
- filename: pinin-ai-modes-api-openapi.yml
  format: yaml
  label: Pinin Modes API
  slug: pinin-ai-modes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-modes-api-openapi.yml
- filename: pinin-ai-restorations-api-openapi.yml
  format: yaml
  label: Pinin Restorations API
  slug: pinin-ai-restorations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-restorations-api-openapi.yml
- filename: pinin-ai-usage-api-openapi.yml
  format: yaml
  label: Pinin Usage API
  slug: pinin-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-usage-api-openapi.yml
- filename: pinin-ai-webhooks-api-openapi.yml
  format: yaml
  label: Pinin Webhooks API
  slug: pinin-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pinin.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 14:13:44 2027 GMT
  host: pinin.ai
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
name: Pinin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pinin
provider_slug: pinin-ai
slug: pinin-ai-domain-security
source_filename: pinin-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinin.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pinin.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinin-ai/security/pinin-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Photo Restoration
- Artificial Intelligence
- Image Processing
- Colorization
- Upscaling
- MCP
- Webhook
---
