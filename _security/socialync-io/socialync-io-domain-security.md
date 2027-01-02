---
api_specs:
- filename: socialync-io-analytics-api-openapi.yml
  format: yaml
  label: Socialync Analytics API
  slug: socialync-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-analytics-api-openapi.yml
- filename: socialync-io-connections-api-openapi.yml
  format: yaml
  label: Socialync Connections API
  slug: socialync-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-connections-api-openapi.yml
- filename: socialync-io-drafts-api-openapi.yml
  format: yaml
  label: Socialync Drafts API
  slug: socialync-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-drafts-api-openapi.yml
- filename: socialync-io-me-api-openapi.yml
  format: yaml
  label: Socialync Me API
  slug: socialync-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-me-api-openapi.yml
- filename: socialync-io-media-api-openapi.yml
  format: yaml
  label: Socialync Media API
  slug: socialync-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-media-api-openapi.yml
- filename: socialync-io-posts-api-openapi.yml
  format: yaml
  label: Socialync Posts API
  slug: socialync-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-posts-api-openapi.yml
- filename: socialync-io-profiles-api-openapi.yml
  format: yaml
  label: Socialync Profiles API
  slug: socialync-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-profiles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: socialync.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 23:24:11 2027 GMT
  host: socialync.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 05:01:30 2027 GMT
  host: www.socialync.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 07:50:00 2027 GMT
  host: mcp.socialync.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Socialync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Socialync, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Socialync
provider_slug: socialync-io
slug: socialync-io-domain-security
source_filename: socialync-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialync.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:24:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.socialync.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 05:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.socialync.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:50:00 2027 GMT\n  hsts: false\ndomains:\n- domain: socialync.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialync-io/security/socialync-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Automation
- Scheduling
- Artificial Intelligence
- Marketing
---
