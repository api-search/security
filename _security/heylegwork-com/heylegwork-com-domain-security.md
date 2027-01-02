---
api_specs:
- filename: heylegwork-com-intents-api-openapi.yml
  format: yaml
  label: Octopus Intents API
  slug: heylegwork-com-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-intents-api-openapi.yml
- filename: heylegwork-com-marketplace-api-openapi.yml
  format: yaml
  label: Octopus Marketplace API
  slug: heylegwork-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-marketplace-api-openapi.yml
- filename: heylegwork-com-me-api-openapi.yml
  format: yaml
  label: Octopus Me API
  slug: heylegwork-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-me-api-openapi.yml
- filename: heylegwork-com-octopus-api-api-openapi.yml
  format: yaml
  label: Octopus Octopus API
  slug: heylegwork-com-octopus-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-octopus-api-api-openapi.yml
- filename: heylegwork-com-register-api-openapi.yml
  format: yaml
  label: Octopus Register API
  slug: heylegwork-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-register-api-openapi.yml
- filename: heylegwork-com-tasks-api-openapi.yml
  format: yaml
  label: Octopus Tasks API
  slug: heylegwork-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-tasks-api-openapi.yml
- filename: heylegwork-com-wallet-api-openapi.yml
  format: yaml
  label: Octopus Wallet API
  slug: heylegwork-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heylegwork.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 17:04:44 2027 GMT
  host: heylegwork.com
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
name: Octopus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octopus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Octopus
provider_slug: heylegwork-com
slug: heylegwork-com-domain-security
source_filename: heylegwork-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heylegwork.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:04:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heylegwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heylegwork-com/security/heylegwork-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Marketplace
- Artificial Intelligence
- Agents
- Human Work
---
