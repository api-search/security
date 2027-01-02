---
api_specs:
- filename: deck-connection-api-openapi.yml
  format: yaml
  label: Deck Connection API
  slug: deck-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deck/openapi/deck-connection-api-openapi.yml
- filename: deck-jobs-api-openapi.yml
  format: yaml
  label: Deck Jobs API
  slug: deck-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deck/openapi/deck-jobs-api-openapi.yml
- filename: deck-link-api-openapi.yml
  format: yaml
  label: Deck Link API
  slug: deck-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deck/openapi/deck-link-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deck.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  8 16:27:50 2027 GMT
  host: deck.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: sandbox.deck.co
  https: false
  https_record:
    present: false
- host: live.deck.co
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deck, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Deck
provider_slug: deck
slug: deck-domain-security
source_filename: deck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deck.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 16:27:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: sandbox.deck.co\n  https_record:\n    present: false\n  https: false\n- host: live.deck.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: deck.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deck/security/deck-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automation
- API Integration
- Enterprise
- Security
---
