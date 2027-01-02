---
api_specs:
- filename: phoslabs-io-audit-api-openapi.yml
  format: yaml
  label: Phos Labs Audit API
  slug: phoslabs-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoslabs-io/openapi/phoslabs-io-audit-api-openapi.yml
- filename: phoslabs-io-copy-api-openapi.yml
  format: yaml
  label: Phos Labs Copy API
  slug: phoslabs-io-copy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoslabs-io/openapi/phoslabs-io-copy-api-openapi.yml
- filename: phoslabs-io-detect-biases-api-openapi.yml
  format: yaml
  label: Phos Labs Detect Biases API
  slug: phoslabs-io-detect-biases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoslabs-io/openapi/phoslabs-io-detect-biases-api-openapi.yml
- filename: phoslabs-io-diagnose-api-openapi.yml
  format: yaml
  label: Phos Labs Diagnose API
  slug: phoslabs-io-diagnose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoslabs-io/openapi/phoslabs-io-diagnose-api-openapi.yml
- filename: phoslabs-io-fix-checkout-api-openapi.yml
  format: yaml
  label: Phos Labs Fix Checkout API
  slug: phoslabs-io-fix-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoslabs-io/openapi/phoslabs-io-fix-checkout-api-openapi.yml
- filename: phoslabs-io-pricing-api-openapi.yml
  format: yaml
  label: Phos Labs Pricing API
  slug: phoslabs-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoslabs-io/openapi/phoslabs-io-pricing-api-openapi.yml
- filename: phoslabs-io-tools-api-openapi.yml
  format: yaml
  label: Phos Labs Tools API
  slug: phoslabs-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoslabs-io/openapi/phoslabs-io-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phoslabs.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 21:33:24 2027 GMT
  host: phoslabs.io
  hsts: false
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
- cert_expires: Jan 21 21:33:24 2027 GMT
  host: mcp.phoslabs.io
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Phos Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phos Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Phos Labs
provider_slug: phoslabs-io
slug: phoslabs-io-domain-security
source_filename: phoslabs-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phoslabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:33:24 2027 GMT\n  hsts: false\n- host: mcp.phoslabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:33:24 2027 GMT\n  hsts: false\ndomains:\n- domain: phoslabs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phoslabs-io/security/phoslabs-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Behavioral Science
- Conversion Optimization
- E-Commerce
- Pricing
- Copywriting
- AI Agents
- MCP
- A2A
- Decision Intelligence
- Agentic Commerce
---
