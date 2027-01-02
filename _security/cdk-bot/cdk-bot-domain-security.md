---
api_specs:
- filename: cdk-bot-games-api-openapi.yml
  format: yaml
  label: CDK Bot Games API
  slug: cdk-bot-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-games-api-openapi.yml
- filename: cdk-bot-meta-api-openapi.yml
  format: yaml
  label: CDK Bot Meta API
  slug: cdk-bot-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-meta-api-openapi.yml
- filename: cdk-bot-orders-api-openapi.yml
  format: yaml
  label: CDK Bot Orders API
  slug: cdk-bot-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-orders-api-openapi.yml
- filename: cdk-bot-purchase-api-openapi.yml
  format: yaml
  label: CDK Bot Purchase API
  slug: cdk-bot-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-purchase-api-openapi.yml
- filename: cdk-bot-refunds-api-openapi.yml
  format: yaml
  label: CDK Bot Refunds API
  slug: cdk-bot-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-refunds-api-openapi.yml
- filename: cdk-bot-status-api-openapi.yml
  format: yaml
  label: CDK Bot Status API
  slug: cdk-bot-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-status-api-openapi.yml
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
  domain: cdk.bot
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 11:02:37 2027 GMT
  host: cdk.bot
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
- cert_expires: Jan 29 16:10:10 2027 GMT
  host: api.cdk.bot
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
name: CDK Bot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CDK Bot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CDK Bot
provider_slug: cdk-bot
slug: cdk-bot-domain-security
source_filename: cdk-bot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cdk.bot\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:02:37 2027 GMT\n  hsts: false\n- host: api.cdk.bot\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:10:10 2027 GMT\n  hsts: false\ndomains:\n- domain: cdk.bot\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cdk-bot/security/cdk-bot-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Digital Products
- Crypto Payments
- Autonomous Agents
---
