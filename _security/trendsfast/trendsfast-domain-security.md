---
api_specs:
- filename: trendsfast-next-move-api-openapi.yml
  format: yaml
  label: TrendsFast Next Move API
  slug: trendsfast-next-move-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsfast/openapi/trendsfast-next-move-api-openapi.yml
- filename: trendsfast-next-moves-api-openapi.yml
  format: yaml
  label: TrendsFast Next Moves API
  slug: trendsfast-next-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsfast/openapi/trendsfast-next-moves-api-openapi.yml
- filename: trendsfast-projects-api-openapi.yml
  format: yaml
  label: TrendsFast Projects API
  slug: trendsfast-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsfast/openapi/trendsfast-projects-api-openapi.yml
- filename: trendsfast-public-api-openapi.yml
  format: yaml
  label: TrendsFast Public API
  slug: trendsfast-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsfast/openapi/trendsfast-public-api-openapi.yml
- filename: trendsfast-trends-api-openapi.yml
  format: yaml
  label: TrendsFast Trends API
  slug: trendsfast-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsfast/openapi/trendsfast-trends-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: trendsfast.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 15:39:30 2027 GMT
  host: trendsfast.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TrendsFast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrendsFast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TrendsFast
provider_slug: trendsfast
slug: trendsfast-domain-security
source_filename: trendsfast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trendsfast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:39:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trendsfast.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trendsfast/security/trendsfast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Trends
- Social Media
- Search
- Artificial Intelligence
---
