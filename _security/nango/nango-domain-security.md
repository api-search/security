---
api_specs:
- filename: nango-actions-api-openapi.yml
  format: yaml
  label: Nango Actions API
  slug: nango-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nango/openapi/nango-actions-api-openapi.yml
- filename: nango-connections-api-openapi.yml
  format: yaml
  label: Nango Connections API
  slug: nango-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nango/openapi/nango-connections-api-openapi.yml
- filename: nango-integrations-api-openapi.yml
  format: yaml
  label: Nango Integrations API
  slug: nango-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nango/openapi/nango-integrations-api-openapi.yml
- filename: nango-proxy-api-openapi.yml
  format: yaml
  label: Nango Proxy API
  slug: nango-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nango/openapi/nango-proxy-api-openapi.yml
- filename: nango-syncs-api-openapi.yml
  format: yaml
  label: Nango Syncs API
  slug: nango-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nango/openapi/nango-syncs-api-openapi.yml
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
  domain: nango.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - zoom
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: www.nango.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: app.nango.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: api.nango.dev
  hsts: true
  hsts_max_age: 5184000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nango Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nango, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nango
provider_slug: nango
slug: nango-domain-security
source_filename: nango-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nango.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: app.nango.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nango.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 5184000\ndomains:\n- domain: nango.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nango/security/nango-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Integration
- OAuth
- Syncing
- Unified API
- Webhook
- Authentication
---
