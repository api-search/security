---
api_specs:
- filename: postbot-cz-balance-api-openapi.yml
  format: yaml
  label: Postbot Balance API
  slug: postbot-cz-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-balance-api-openapi.yml
- filename: postbot-cz-keys-api-openapi.yml
  format: yaml
  label: Postbot Keys API
  slug: postbot-cz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-keys-api-openapi.yml
- filename: postbot-cz-oneoff-api-openapi.yml
  format: yaml
  label: Postbot Oneoff API
  slug: postbot-cz-oneoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-oneoff-api-openapi.yml
- filename: postbot-cz-order-status-api-openapi.yml
  format: yaml
  label: Postbot Order Status API
  slug: postbot-cz-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-order-status-api-openapi.yml
- filename: postbot-cz-orders-api-openapi.yml
  format: yaml
  label: Postbot Orders API
  slug: postbot-cz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-orders-api-openapi.yml
- filename: postbot-cz-preview-api-openapi.yml
  format: yaml
  label: Postbot Preview API
  slug: postbot-cz-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-preview-api-openapi.yml
- filename: postbot-cz-send-api-openapi.yml
  format: yaml
  label: Postbot Send API
  slug: postbot-cz-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-send-api-openapi.yml
- filename: postbot-cz-top-up-api-openapi.yml
  format: yaml
  label: Postbot Top Up API
  slug: postbot-cz-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-top-up-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-21'
    index:
    - alpn:
      - h2
      target: postbot.cz
    published: true
  dnssec: true
  domain: postbot.cz
  spf: true
hosts:
- cert_expires: Jan 31 17:01:27 2027 GMT
  host: postbot.cz
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Postbot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Postbot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Postbot
provider_slug: postbot-cz
slug: postbot-cz-domain-security
source_filename: postbot-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postbot.cz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:01:27 2027 GMT\n  hsts: false\ndomains:\n- domain: postbot.cz\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: true\n    index:\n    - target: postbot.cz\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/postbot-cz/security/postbot-cz-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Mail
- Czech Republic
- CLI
---
