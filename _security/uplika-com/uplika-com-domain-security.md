---
api_specs:
- filename: uplika-com-automations-api-openapi.yml
  format: yaml
  label: Uplika Automations API
  slug: uplika-com-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-automations-api-openapi.yml
- filename: uplika-com-connecting-channels-api-openapi.yml
  format: yaml
  label: Uplika Connecting channels API
  slug: uplika-com-connecting-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-connecting-channels-api-openapi.yml
- filename: uplika-com-errors-api-openapi.yml
  format: yaml
  label: Uplika Errors API
  slug: uplika-com-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-errors-api-openapi.yml
- filename: uplika-com-inbox-and-contacts-api-openapi.yml
  format: yaml
  label: Uplika Inbox and contacts API
  slug: uplika-com-inbox-and-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-inbox-and-contacts-api-openapi.yml
- filename: uplika-com-media-api-openapi.yml
  format: yaml
  label: Uplika Media API
  slug: uplika-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-media-api-openapi.yml
- filename: uplika-com-platforms-api-openapi.yml
  format: yaml
  label: Uplika Platforms API
  slug: uplika-com-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-platforms-api-openapi.yml
- filename: uplika-com-posts-api-openapi.yml
  format: yaml
  label: Uplika Posts API
  slug: uplika-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-posts-api-openapi.yml
- filename: uplika-com-replies-and-insights-api-openapi.yml
  format: yaml
  label: Uplika Replies and insights API
  slug: uplika-com-replies-and-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-replies-and-insights-api-openapi.yml
- filename: uplika-com-troubleshooting-and-faq-api-openapi.yml
  format: yaml
  label: Uplika Troubleshooting and FAQ API
  slug: uplika-com-troubleshooting-and-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplika-com/openapi/uplika-com-troubleshooting-and-faq-api-openapi.yml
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
  domain: uplika.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 07:36:03 2027 GMT
  host: uplika.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:19:20 2027 GMT
  host: api.uplika.com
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
name: Uplika Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uplika, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Uplika
provider_slug: uplika-com
slug: uplika-com-domain-security
source_filename: uplika-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uplika.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:36:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.uplika.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:19:20 2027 GMT\n  hsts: null\ndomains:\n- domain: uplika.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uplika-com/security/uplika-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- AI Agents
- Multi-Channel Publishing
- Automation
- Marketing
---
