---
api_specs:
- filename: stratumapis-com-suites-api-openapi.yml
  format: yaml
  label: Stratum Suites API
  slug: stratumapis-com-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratumapis-com/openapi/stratumapis-com-suites-api-openapi.yml
- filename: stratumapis-com-transactions-api-openapi.yml
  format: yaml
  label: Stratum Transactions API
  slug: stratumapis-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratumapis-com/openapi/stratumapis-com-transactions-api-openapi.yml
- filename: stratumapis-com-webhooks-api-openapi.yml
  format: yaml
  label: Stratum Webhooks API
  slug: stratumapis-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratumapis-com/openapi/stratumapis-com-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stratumapis.com
  spf: true
hosts:
- cert_expires: Jan 25 19:39:12 2027 GMT
  host: stratumapis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stratum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stratum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stratum
provider_slug: stratumapis-com
slug: stratumapis-com-domain-security
source_filename: stratumapis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stratumapis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:39:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stratumapis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stratumapis-com/security/stratumapis-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AML
- Compliance
- United Kingdom
- Finance
---
