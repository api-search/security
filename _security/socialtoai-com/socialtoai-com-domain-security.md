---
api_specs:
- filename: socialtoai-com-account-api-openapi.yml
  format: yaml
  label: socialtoai-com Account API
  slug: socialtoai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-account-api-openapi.yml
- filename: socialtoai-com-call-api-openapi.yml
  format: yaml
  label: socialtoai-com Call API
  slug: socialtoai-com-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-call-api-openapi.yml
- filename: socialtoai-com-capabilities-api-openapi.yml
  format: yaml
  label: socialtoai-com Capabilities API
  slug: socialtoai-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-capabilities-api-openapi.yml
- filename: socialtoai-com-comments-api-openapi.yml
  format: yaml
  label: socialtoai-com Comments API
  slug: socialtoai-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-comments-api-openapi.yml
- filename: socialtoai-com-detail-api-openapi.yml
  format: yaml
  label: socialtoai-com Detail API
  slug: socialtoai-com-detail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-detail-api-openapi.yml
- filename: socialtoai-com-find-api-openapi.yml
  format: yaml
  label: socialtoai-com Find API
  slug: socialtoai-com-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-find-api-openapi.yml
- filename: socialtoai-com-search-api-openapi.yml
  format: yaml
  label: socialtoai-com Search API
  slug: socialtoai-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-search-api-openapi.yml
- filename: socialtoai-com-trending-api-openapi.yml
  format: yaml
  label: socialtoai-com Trending API
  slug: socialtoai-com-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-trending-api-openapi.yml
- filename: socialtoai-com-user-posts-api-openapi.yml
  format: yaml
  label: socialtoai-com User Posts API
  slug: socialtoai-com-user-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-user-posts-api-openapi.yml
- filename: socialtoai-com-user-profile-api-openapi.yml
  format: yaml
  label: socialtoai-com User Profile API
  slug: socialtoai-com-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialtoai-com/openapi/socialtoai-com-user-profile-api-openapi.yml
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
  domain: socialtoai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 09:04:59 2027 GMT
  host: socialtoai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 23:55:05 2027 GMT
  host: api.socialtoai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: socialtoai-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for socialtoai-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: socialtoai-com
provider_slug: socialtoai-com
slug: socialtoai-com-domain-security
source_filename: socialtoai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialtoai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:04:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.socialtoai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:55:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: socialtoai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialtoai-com/security/socialtoai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Artificial Intelligence
- Data API
- MCP
- Analytics
---
