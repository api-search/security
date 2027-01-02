---
api_specs:
- filename: fuxux-com-accounts-api-openapi.yml
  format: yaml
  label: Fuxux Accounts API
  slug: fuxux-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-accounts-api-openapi.yml
- filename: fuxux-com-ai-api-openapi.yml
  format: yaml
  label: Fuxux AI API
  slug: fuxux-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-ai-api-openapi.yml
- filename: fuxux-com-analytics-api-openapi.yml
  format: yaml
  label: Fuxux Analytics API
  slug: fuxux-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-analytics-api-openapi.yml
- filename: fuxux-com-dashboard-api-openapi.yml
  format: yaml
  label: Fuxux Dashboard API
  slug: fuxux-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-dashboard-api-openapi.yml
- filename: fuxux-com-media-api-openapi.yml
  format: yaml
  label: Fuxux Media API
  slug: fuxux-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-media-api-openapi.yml
- filename: fuxux-com-posts-api-openapi.yml
  format: yaml
  label: Fuxux Posts API
  slug: fuxux-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-posts-api-openapi.yml
- filename: fuxux-com-settings-api-openapi.yml
  format: yaml
  label: Fuxux Settings API
  slug: fuxux-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-settings-api-openapi.yml
- filename: fuxux-com-usage-api-openapi.yml
  format: yaml
  label: Fuxux Usage API
  slug: fuxux-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuxux-com/openapi/fuxux-com-usage-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: fuxux.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 23 22:32:19 2027 GMT
  host: fuxux.com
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
- cert_expires: Feb 11 13:00:39 2027 GMT
  host: www.fuxux.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fuxux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fuxux, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fuxux
provider_slug: fuxux-com
slug: fuxux-com-domain-security
source_filename: fuxux-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fuxux.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 22:32:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.fuxux.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:00:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fuxux.com\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fuxux-com/security/fuxux-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Social Media Scheduler
- Creator Tools
- AI Captions
- Cross-Posting
- Multi-Platform Publishing
- Small Teams
---
