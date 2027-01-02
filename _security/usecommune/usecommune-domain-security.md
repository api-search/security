---
api_specs:
- filename: usecommune-articles-api-openapi.yml
  format: yaml
  label: Commune Articles API
  slug: usecommune-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-articles-api-openapi.yml
- filename: usecommune-engagement-api-openapi.yml
  format: yaml
  label: Commune Engagement API
  slug: usecommune-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-engagement-api-openapi.yml
- filename: usecommune-event-delivery-api-openapi.yml
  format: yaml
  label: Commune Event delivery API
  slug: usecommune-event-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-event-delivery-api-openapi.yml
- filename: usecommune-highlights-api-openapi.yml
  format: yaml
  label: Commune Highlights API
  slug: usecommune-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-highlights-api-openapi.yml
- filename: usecommune-messages-api-openapi.yml
  format: yaml
  label: Commune Messages API
  slug: usecommune-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-messages-api-openapi.yml
- filename: usecommune-metrics-api-openapi.yml
  format: yaml
  label: Commune Metrics API
  slug: usecommune-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-metrics-api-openapi.yml
- filename: usecommune-newsletters-api-openapi.yml
  format: yaml
  label: Commune Newsletters API
  slug: usecommune-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-newsletters-api-openapi.yml
- filename: usecommune-platform-api-openapi.yml
  format: yaml
  label: Commune Platform API
  slug: usecommune-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-platform-api-openapi.yml
- filename: usecommune-search-api-openapi.yml
  format: yaml
  label: Commune Search API
  slug: usecommune-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-search-api-openapi.yml
- filename: usecommune-senders-api-openapi.yml
  format: yaml
  label: Commune Senders API
  slug: usecommune-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-senders-api-openapi.yml
- filename: usecommune-sends-api-openapi.yml
  format: yaml
  label: Commune Sends API
  slug: usecommune-sends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-sends-api-openapi.yml
- filename: usecommune-subscriber-tags-api-openapi.yml
  format: yaml
  label: Commune Subscriber tags API
  slug: usecommune-subscriber-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-subscriber-tags-api-openapi.yml
- filename: usecommune-subscribers-api-openapi.yml
  format: yaml
  label: Commune Subscribers API
  slug: usecommune-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-subscribers-api-openapi.yml
- filename: usecommune-team-api-openapi.yml
  format: yaml
  label: Commune Team API
  slug: usecommune-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-team-api-openapi.yml
- filename: usecommune-threads-api-openapi.yml
  format: yaml
  label: Commune Threads API
  slug: usecommune-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-threads-api-openapi.yml
- filename: usecommune-users-api-openapi.yml
  format: yaml
  label: Commune Users API
  slug: usecommune-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-users-api-openapi.yml
- filename: usecommune-webhooks-api-openapi.yml
  format: yaml
  label: Commune Webhooks API
  slug: usecommune-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-webhooks-api-openapi.yml
- filename: usecommune-website-domains-api-openapi.yml
  format: yaml
  label: Commune Website domains API
  slug: usecommune-website-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecommune/openapi/usecommune-website-domains-api-openapi.yml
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
  domain: usecommune.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usecommune.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 07:10:41 2027 GMT
  host: usecommune.com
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
- cert_expires: Feb  7 21:04:03 2027 GMT
  host: api-reference.usecommune.dev
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 07:10:41 2027 GMT
  host: api.usecommune.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Commune Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Commune, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Commune
provider_slug: usecommune
slug: usecommune-domain-security
source_filename: usecommune-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usecommune.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 07:10:41 2027 GMT\n  hsts: false\n- host: api-reference.usecommune.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 21:04:03 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.usecommune.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 07:10:41 2027 GMT\n  hsts: null\ndomains:\n- domain: usecommune.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: usecommune.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usecommune/security/usecommune-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Newsletters
- Email
- Community
- Publishing
- Creator Economy
- Subscribers
- Webhook
- MCP
- Analytics
- Content
---
