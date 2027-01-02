---
api_specs:
- filename: redly-dev-account-api-openapi.yml
  format: yaml
  label: Redly Account API
  slug: redly-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-account-api-openapi.yml
- filename: redly-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Redly Agent sign-up API
  slug: redly-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-agent-sign-up-api-openapi.yml
- filename: redly-dev-events-api-openapi.yml
  format: yaml
  label: Redly Events API
  slug: redly-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-events-api-openapi.yml
- filename: redly-dev-monitors-api-openapi.yml
  format: yaml
  label: Redly Monitors API
  slug: redly-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-monitors-api-openapi.yml
- filename: redly-dev-seo-api-openapi.yml
  format: yaml
  label: Redly Seo API
  slug: redly-dev-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-seo-api-openapi.yml
- filename: redly-dev-social-api-openapi.yml
  format: yaml
  label: Redly Social API
  slug: redly-dev-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-social-api-openapi.yml
- filename: redly-dev-webhooks-api-openapi.yml
  format: yaml
  label: Redly Webhooks API
  slug: redly-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: redly.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 06:52:47 2027 GMT
  host: redly.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Redly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Redly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Redly
provider_slug: redly-dev
slug: redly-dev-domain-security
source_filename: redly-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: redly.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 06:52:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: redly.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/redly-dev/security/redly-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Social Media
- Social Data
- Market Data
- Web Traffic
- App Analytics
- E-Commerce
- MCP
---
