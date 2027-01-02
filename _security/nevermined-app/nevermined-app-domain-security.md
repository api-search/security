---
api_specs:
- filename: nevermined-app-agent-services-catalog-api-openapi.yml
  format: yaml
  label: Nevermined Agent Services Catalog API
  slug: nevermined-app-agent-services-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-agent-services-catalog-api-openapi.yml
- filename: nevermined-app-ard-registry-api-openapi.yml
  format: yaml
  label: Nevermined ARD Registry API
  slug: nevermined-app-ard-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-ard-registry-api-openapi.yml
- filename: nevermined-app-delegation-api-openapi.yml
  format: yaml
  label: Nevermined Delegation API
  slug: nevermined-app-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-delegation-api-openapi.yml
- filename: nevermined-app-info-api-openapi.yml
  format: yaml
  label: Nevermined Info API
  slug: nevermined-app-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-info-api-openapi.yml
- filename: nevermined-app-oauth-api-openapi.yml
  format: yaml
  label: Nevermined OAuth API
  slug: nevermined-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-oauth-api-openapi.yml
- filename: nevermined-app-organizations-integration-api-openapi.yml
  format: yaml
  label: Nevermined Organizations - Integration API
  slug: nevermined-app-organizations-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-organizations-integration-api-openapi.yml
- filename: nevermined-app-payment-methods-api-openapi.yml
  format: yaml
  label: Nevermined Payment Methods API
  slug: nevermined-app-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-payment-methods-api-openapi.yml
- filename: nevermined-app-protocol-api-openapi.yml
  format: yaml
  label: Nevermined Protocol API
  slug: nevermined-app-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-protocol-api-openapi.yml
- filename: nevermined-app-router-api-openapi.yml
  format: yaml
  label: Nevermined Router API
  slug: nevermined-app-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-router-api-openapi.yml
- filename: nevermined-app-subscription-agent-api-openapi.yml
  format: yaml
  label: Nevermined Subscription - Agent API
  slug: nevermined-app-subscription-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-subscription-agent-api-openapi.yml
- filename: nevermined-app-subscription-api-openapi.yml
  format: yaml
  label: Nevermined Subscription API
  slug: nevermined-app-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-subscription-api-openapi.yml
- filename: nevermined-app-well-known-api-openapi.yml
  format: yaml
  label: Nevermined Well Known API
  slug: nevermined-app-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-well-known-api-openapi.yml
- filename: nevermined-app-x402-api-openapi.yml
  format: yaml
  label: Nevermined X402 API
  slug: nevermined-app-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-x402-api-openapi.yml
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
  domain: nevermined.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 15:39:33 2027 GMT
  host: nevermined.app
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
- cert_expires: Feb 24 11:35:52 2027 GMT
  host: api.live.nevermined.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nevermined Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nevermined, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nevermined
provider_slug: nevermined-app
slug: nevermined-app-domain-security
source_filename: nevermined-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nevermined.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:39:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.live.nevermined.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:35:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nevermined.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nevermined-app/security/nevermined-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Artificial Intelligence
- Platform
- Fintech
- AI Agents
---
