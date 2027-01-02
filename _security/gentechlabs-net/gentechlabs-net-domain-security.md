---
api_specs:
- filename: gentechlabs-net-gentech-labs-x402-gateway-api-openapi.yml
  format: yaml
  label: GenTech Labs GenTech Labs X402 Gateway API
  slug: gentechlabs-net-gentech-labs-x402-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-gentech-labs-x402-gateway-api-openapi.yml
- filename: gentechlabs-net-health-api-openapi.yml
  format: yaml
  label: GenTech Labs Health API
  slug: gentechlabs-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-health-api-openapi.yml
- filename: gentechlabs-net-openapi-json-api-openapi.yml
  format: yaml
  label: GenTech Labs Openapi.json API
  slug: gentechlabs-net-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-openapi-json-api-openapi.yml
- filename: gentechlabs-net-paid-api-openapi.yml
  format: yaml
  label: GenTech Labs Paid API
  slug: gentechlabs-net-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-paid-api-openapi.yml
- filename: gentechlabs-net-status-api-openapi.yml
  format: yaml
  label: GenTech Labs Status API
  slug: gentechlabs-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-status-api-openapi.yml
- filename: gentechlabs-net-well-known-api-openapi.yml
  format: yaml
  label: GenTech Labs .well Known API
  slug: gentechlabs-net-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gentechlabs.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 08:16:10 2027 GMT
  host: gentechlabs.net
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
- cert_expires: Feb 14 22:07:51 2027 GMT
  host: api.gentechlabs.net
  hsts: null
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
name: GenTech Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GenTech Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: GenTech Labs
provider_slug: gentechlabs-net
slug: gentechlabs-net-domain-security
source_filename: gentechlabs-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gentechlabs.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:16:10 2027 GMT\n  hsts: false\n- host: api.gentechlabs.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:07:51 2027 GMT\n  hsts: null\ndomains:\n- domain: gentechlabs.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gentechlabs-net/security/gentechlabs-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agent Economy
- Blockchain
- Payments
- USDC
- Identity
---
