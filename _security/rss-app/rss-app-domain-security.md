---
api_specs:
- filename: rss-app-bundles-api-openapi.yml
  format: yaml
  label: RSS.app Bundles API
  slug: rss-app-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rss-app/openapi/rss-app-bundles-api-openapi.yml
- filename: rss-app-feed-api-openapi.yml
  format: yaml
  label: RSS.app Feed API
  slug: rss-app-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rss-app/openapi/rss-app-feed-api-openapi.yml
- filename: rss-app-rss-app-api-api-openapi.yml
  format: yaml
  label: RSS.app RSS.app API
  slug: rss-app-rss-app-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rss-app/openapi/rss-app-rss-app-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: rss.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 07:38:05 2027 GMT
  host: rss.app
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 07:38:05 2027 GMT
  host: api.rss.app
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RSS.app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RSS.app, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: RSS.app
provider_slug: rss-app
slug: rss-app-domain-security
source_filename: rss-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rss.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:38:05 2027 GMT\n  hsts: false\n- host: api.rss.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:38:05 2027 GMT\n  hsts: null\ndomains:\n- domain: rss.app\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rss-app/security/rss-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- RSS
- No-Code
- Automation
- Content
---
