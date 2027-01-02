---
api_specs:
- filename: ogfetch-dev-account-api-openapi.yml
  format: yaml
  label: ogfetch Account API
  slug: ogfetch-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-account-api-openapi.yml
- filename: ogfetch-dev-checkout-api-openapi.yml
  format: yaml
  label: ogfetch Checkout API
  slug: ogfetch-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-checkout-api-openapi.yml
- filename: ogfetch-dev-fetch-api-openapi.yml
  format: yaml
  label: ogfetch Fetch API
  slug: ogfetch-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-fetch-api-openapi.yml
- filename: ogfetch-dev-pricing-api-openapi.yml
  format: yaml
  label: ogfetch Pricing API
  slug: ogfetch-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-pricing-api-openapi.yml
- filename: ogfetch-dev-signup-api-openapi.yml
  format: yaml
  label: ogfetch Signup API
  slug: ogfetch-dev-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-signup-api-openapi.yml
- filename: ogfetch-dev-top-up-api-openapi.yml
  format: yaml
  label: ogfetch Top Up API
  slug: ogfetch-dev-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-top-up-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ogfetch.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  3 04:45:51 2027 GMT
  host: ogfetch.dev
  hsts: false
  https: true
  https_record:
    alpn:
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
name: ogfetch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ogfetch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ogfetch
provider_slug: ogfetch-dev
slug: ogfetch-dev-domain-security
source_filename: ogfetch-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ogfetch.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 04:45:51 2027 GMT\n  hsts: false\ndomains:\n- domain: ogfetch.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ogfetch-dev/security/ogfetch-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- URL Metadata
- Open Graph
- Link Previews
- Web Scraping
- SEO
- AI Agents
- MCP
---
