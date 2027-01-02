---
api_specs:
- filename: flexisite-io-blocks-api-openapi.yml
  format: yaml
  label: FlexiSite.io Blocks API
  slug: flexisite-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-blocks-api-openapi.yml
- filename: flexisite-io-commerce-api-openapi.yml
  format: yaml
  label: FlexiSite.io Commerce API
  slug: flexisite-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-commerce-api-openapi.yml
- filename: flexisite-io-drafts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Drafts API
  slug: flexisite-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-drafts-api-openapi.yml
- filename: flexisite-io-facts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Facts API
  slug: flexisite-io-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-facts-api-openapi.yml
- filename: flexisite-io-me-api-openapi.yml
  format: yaml
  label: FlexiSite.io Me API
  slug: flexisite-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-me-api-openapi.yml
- filename: flexisite-io-media-api-openapi.yml
  format: yaml
  label: FlexiSite.io Media API
  slug: flexisite-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-media-api-openapi.yml
- filename: flexisite-io-quick-build-api-openapi.yml
  format: yaml
  label: FlexiSite.io Quick Build API
  slug: flexisite-io-quick-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-quick-build-api-openapi.yml
- filename: flexisite-io-subdomains-api-openapi.yml
  format: yaml
  label: FlexiSite.io Subdomains API
  slug: flexisite-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-subdomains-api-openapi.yml
- filename: flexisite-io-templates-api-openapi.yml
  format: yaml
  label: FlexiSite.io Templates API
  slug: flexisite-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-templates-api-openapi.yml
- filename: flexisite-io-validate-api-openapi.yml
  format: yaml
  label: FlexiSite.io Validate API
  slug: flexisite-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-validate-api-openapi.yml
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
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: flexisite.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 19:05:58 2027 GMT
  host: flexisite.io
  hsts: true
  hsts_max_age: 63072000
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
name: FlexiSite.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlexiSite.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: FlexiSite.io
provider_slug: flexisite-io
slug: flexisite-io-domain-security
source_filename: flexisite-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flexisite.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:05:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flexisite.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flexisite-io/security/flexisite-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Website Builder
- Booking
- E-Commerce
- Payments
- MCP
- Small Business
- AI Agents
---
