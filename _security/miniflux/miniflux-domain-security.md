---
api_specs:
- filename: miniflux-api-keys-api-openapi.yml
  format: yaml
  label: Miniflux Api Keys API
  slug: miniflux-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-api-keys-api-openapi.yml
- filename: miniflux-categories-api-openapi.yml
  format: yaml
  label: Miniflux Categories API
  slug: miniflux-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-categories-api-openapi.yml
- filename: miniflux-enclosures-api-openapi.yml
  format: yaml
  label: Miniflux Enclosures API
  slug: miniflux-enclosures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-enclosures-api-openapi.yml
- filename: miniflux-entries-api-openapi.yml
  format: yaml
  label: Miniflux Entries API
  slug: miniflux-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-entries-api-openapi.yml
- filename: miniflux-export-api-openapi.yml
  format: yaml
  label: Miniflux Export API
  slug: miniflux-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-export-api-openapi.yml
- filename: miniflux-feeds-api-openapi.yml
  format: yaml
  label: Miniflux Feeds API
  slug: miniflux-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-feeds-api-openapi.yml
- filename: miniflux-import-api-openapi.yml
  format: yaml
  label: Miniflux Import API
  slug: miniflux-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-import-api-openapi.yml
- filename: miniflux-integrations-api-openapi.yml
  format: yaml
  label: Miniflux Integrations API
  slug: miniflux-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-integrations-api-openapi.yml
- filename: miniflux-liveness-api-openapi.yml
  format: yaml
  label: Miniflux Liveness API
  slug: miniflux-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-liveness-api-openapi.yml
- filename: miniflux-me-api-openapi.yml
  format: yaml
  label: Miniflux Me API
  slug: miniflux-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-me-api-openapi.yml
- filename: miniflux-readiness-api-openapi.yml
  format: yaml
  label: Miniflux Readiness API
  slug: miniflux-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-readiness-api-openapi.yml
- filename: miniflux-users-api-openapi.yml
  format: yaml
  label: Miniflux Users API
  slug: miniflux-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-users-api-openapi.yml
- filename: miniflux-version-api-openapi.yml
  format: yaml
  label: Miniflux Version API
  slug: miniflux-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-version-api-openapi.yml
- filename: miniflux-discover-api-openapi.yml
  format: yaml
  label: Miniflux Discover API
  slug: miniflux-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-discover-api-openapi.yml
- filename: miniflux-flush-history-api-openapi.yml
  format: yaml
  label: Miniflux Flush History API
  slug: miniflux-flush-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-flush-history-api-openapi.yml
- filename: miniflux-healthz-api-openapi.yml
  format: yaml
  label: Miniflux Healthz API
  slug: miniflux-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-healthz-api-openapi.yml
- filename: miniflux-icons-api-openapi.yml
  format: yaml
  label: Miniflux Icons API
  slug: miniflux-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-icons-api-openapi.yml
- filename: miniflux-readyz-api-openapi.yml
  format: yaml
  label: Miniflux Readyz API
  slug: miniflux-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-readyz-api-openapi.yml
- filename: miniflux-health-check-api-openapi.yml
  format: yaml
  label: Miniflux Health Check API
  slug: miniflux-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miniflux/openapi/miniflux-health-check-api-openapi.yml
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
  domain: miniflux.app
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Jan 26 12:14:20 2027 GMT
  host: miniflux.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Miniflux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Miniflux, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Miniflux
provider_slug: miniflux
slug: miniflux-domain-security
source_filename: miniflux-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: miniflux.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:14:20 2027 GMT\n  hsts: false\ndomains:\n- domain: miniflux.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/miniflux/security/miniflux-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Feed Reader
- Open Source
- Self-Hosted
- Minimalist
- Privacy
---
