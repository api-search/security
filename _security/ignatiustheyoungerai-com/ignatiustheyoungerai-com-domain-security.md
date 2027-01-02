---
api_specs:
- filename: ignatiustheyoungerai-com-catalogue-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Catalogue API
  slug: ignatiustheyoungerai-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-catalogue-api-openapi.yml
- filename: ignatiustheyoungerai-com-fde-lessons-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Fde Lessons API
  slug: ignatiustheyoungerai-com-fde-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-fde-lessons-api-openapi.yml
- filename: ignatiustheyoungerai-com-fde-playbooks-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Fde Playbooks API
  slug: ignatiustheyoungerai-com-fde-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-fde-playbooks-api-openapi.yml
- filename: ignatiustheyoungerai-com-fde-preship-checklist-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Fde Preship Checklist API
  slug: ignatiustheyoungerai-com-fde-preship-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-fde-preship-checklist-api-openapi.yml
- filename: ignatiustheyoungerai-com-pricing-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Pricing API
  slug: ignatiustheyoungerai-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-pricing-api-openapi.yml
- filename: ignatiustheyoungerai-com-stats-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Stats API
  slug: ignatiustheyoungerai-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-stats-api-openapi.yml
- filename: ignatiustheyoungerai-com-warn-feed-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Warn Feed API
  slug: ignatiustheyoungerai-com-warn-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-warn-feed-api-openapi.yml
- filename: ignatiustheyoungerai-com-well-known-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI .well Known API
  slug: ignatiustheyoungerai-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-well-known-api-openapi.yml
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
  domain: ignatiustheyoungerai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 09:37:32 2027 GMT
  host: ignatiustheyoungerai.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  9 07:43:23 2027 GMT
  host: api.ignatiustheyoungerai.com
  hsts: true
  hsts_max_age: 15552000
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
name: Ignatius The Younger AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ignatius The Younger AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ignatius The Younger AI
provider_slug: ignatiustheyoungerai-com
slug: ignatiustheyoungerai-com-domain-security
source_filename: ignatiustheyoungerai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ignatiustheyoungerai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:37:32 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.ignatiustheyoungerai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:43:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ignatiustheyoungerai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ignatiustheyoungerai-com/security/ignatiustheyoungerai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Verification
- AI Risk
- AI Accountability
- Pricing Intelligence
- Agent API
---
