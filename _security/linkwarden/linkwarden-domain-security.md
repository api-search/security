---
api_specs:
- filename: linkwarden-archives-api-openapi.yml
  format: yaml
  label: Linkwarden Archives API
  slug: linkwarden-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-archives-api-openapi.yml
- filename: linkwarden-auth-api-openapi.yml
  format: yaml
  label: Linkwarden Auth API
  slug: linkwarden-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-auth-api-openapi.yml
- filename: linkwarden-avatar-api-openapi.yml
  format: yaml
  label: Linkwarden Avatar API
  slug: linkwarden-avatar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-avatar-api-openapi.yml
- filename: linkwarden-collections-api-openapi.yml
  format: yaml
  label: Linkwarden Collections API
  slug: linkwarden-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-collections-api-openapi.yml
- filename: linkwarden-config-api-openapi.yml
  format: yaml
  label: Linkwarden Config API
  slug: linkwarden-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-config-api-openapi.yml
- filename: linkwarden-dashboard-api-openapi.yml
  format: yaml
  label: Linkwarden Dashboard API
  slug: linkwarden-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-dashboard-api-openapi.yml
- filename: linkwarden-favicon-api-openapi.yml
  format: yaml
  label: Linkwarden Favicon API
  slug: linkwarden-favicon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-favicon-api-openapi.yml
- filename: linkwarden-highlights-api-openapi.yml
  format: yaml
  label: Linkwarden Highlights API
  slug: linkwarden-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-highlights-api-openapi.yml
- filename: linkwarden-links-api-openapi.yml
  format: yaml
  label: Linkwarden Links API
  slug: linkwarden-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-links-api-openapi.yml
- filename: linkwarden-logins-api-openapi.yml
  format: yaml
  label: Linkwarden Logins API
  slug: linkwarden-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-logins-api-openapi.yml
- filename: linkwarden-migration-api-openapi.yml
  format: yaml
  label: Linkwarden Migration API
  slug: linkwarden-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-migration-api-openapi.yml
- filename: linkwarden-preserved-api-openapi.yml
  format: yaml
  label: Linkwarden Preserved API
  slug: linkwarden-preserved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-preserved-api-openapi.yml
- filename: linkwarden-public-api-openapi.yml
  format: yaml
  label: Linkwarden Public API
  slug: linkwarden-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-public-api-openapi.yml
- filename: linkwarden-rss-api-openapi.yml
  format: yaml
  label: Linkwarden RSS API
  slug: linkwarden-rss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-rss-api-openapi.yml
- filename: linkwarden-search-api-openapi.yml
  format: yaml
  label: Linkwarden Search API
  slug: linkwarden-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-search-api-openapi.yml
- filename: linkwarden-session-api-openapi.yml
  format: yaml
  label: Linkwarden Session API
  slug: linkwarden-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-session-api-openapi.yml
- filename: linkwarden-tags-api-openapi.yml
  format: yaml
  label: Linkwarden Tags API
  slug: linkwarden-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-tags-api-openapi.yml
- filename: linkwarden-tokens-api-openapi.yml
  format: yaml
  label: Linkwarden Tokens API
  slug: linkwarden-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-tokens-api-openapi.yml
- filename: linkwarden-users-api-openapi.yml
  format: yaml
  label: Linkwarden Users API
  slug: linkwarden-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-users-api-openapi.yml
- filename: linkwarden-worker-api-openapi.yml
  format: yaml
  label: Linkwarden Worker API
  slug: linkwarden-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkwarden/openapi/linkwarden-worker-api-openapi.yml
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
  domain: linkwarden.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 02:41:50 2027 GMT
  host: linkwarden.app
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
- cert_expires: Jan 23 02:41:50 2027 GMT
  host: docs.linkwarden.app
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
- host: api.linkwarden.app
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Linkwarden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linkwarden, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Linkwarden
provider_slug: linkwarden
slug: linkwarden-domain-security
source_filename: linkwarden-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linkwarden.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:41:50 2027 GMT\n  hsts: false\n- host: docs.linkwarden.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:41:50 2027 GMT\n  hsts: false\n- host: api.linkwarden.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: linkwarden.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/linkwarden/security/linkwarden-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Bookmarking
- Open Source
- Self-Hosted
- Productivity
---
