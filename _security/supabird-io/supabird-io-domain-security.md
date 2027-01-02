---
api_specs:
- filename: supabird-io-account-api-openapi.yml
  format: yaml
  label: SupaBird Account API
  slug: supabird-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-account-api-openapi.yml
- filename: supabird-io-analytics-api-openapi.yml
  format: yaml
  label: SupaBird Analytics API
  slug: supabird-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-analytics-api-openapi.yml
- filename: supabird-io-ideas-api-openapi.yml
  format: yaml
  label: SupaBird Ideas API
  slug: supabird-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-ideas-api-openapi.yml
- filename: supabird-io-library-api-openapi.yml
  format: yaml
  label: SupaBird Library API
  slug: supabird-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-library-api-openapi.yml
- filename: supabird-io-media-api-openapi.yml
  format: yaml
  label: SupaBird Media API
  slug: supabird-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-media-api-openapi.yml
- filename: supabird-io-posting-slots-api-openapi.yml
  format: yaml
  label: SupaBird Posting slots API
  slug: supabird-io-posting-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posting-slots-api-openapi.yml
- filename: supabird-io-posts-api-openapi.yml
  format: yaml
  label: SupaBird Posts API
  slug: supabird-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posts-api-openapi.yml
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
  domain: supabird.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 17:13:43 2027 GMT
  host: supabird.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 09:29:05 2027 GMT
  host: api.supabird.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SupaBird Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SupaBird, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SupaBird
provider_slug: supabird-io
slug: supabird-io-domain-security
source_filename: supabird-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supabird.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:13:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.supabird.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:29:05 2027 GMT\n  hsts: null\ndomains:\n- domain: supabird.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supabird-io/security/supabird-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Artificial Intelligence
- Marketing
- Content Generation
---
