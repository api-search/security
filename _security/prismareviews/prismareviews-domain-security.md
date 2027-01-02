---
api_specs:
- filename: prismareviews-connections-api-openapi.yml
  format: yaml
  label: Prisma Reviews Connections API
  slug: prismareviews-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-connections-api-openapi.yml
- filename: prismareviews-locations-api-openapi.yml
  format: yaml
  label: Prisma Reviews Locations API
  slug: prismareviews-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-locations-api-openapi.yml
- filename: prismareviews-platforms-api-openapi.yml
  format: yaml
  label: Prisma Reviews Platforms API
  slug: prismareviews-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-platforms-api-openapi.yml
- filename: prismareviews-replies-api-openapi.yml
  format: yaml
  label: Prisma Reviews Replies API
  slug: prismareviews-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-replies-api-openapi.yml
- filename: prismareviews-reviews-api-openapi.yml
  format: yaml
  label: Prisma Reviews Reviews API
  slug: prismareviews-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-reviews-api-openapi.yml
- filename: prismareviews-stats-api-openapi.yml
  format: yaml
  label: Prisma Reviews Stats API
  slug: prismareviews-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-stats-api-openapi.yml
- filename: prismareviews-usage-api-openapi.yml
  format: yaml
  label: Prisma Reviews Usage API
  slug: prismareviews-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-usage-api-openapi.yml
- filename: prismareviews-webhooks-api-openapi.yml
  format: yaml
  label: Prisma Reviews Webhooks API
  slug: prismareviews-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismareviews/openapi/prismareviews-webhooks-api-openapi.yml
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
  domain: prismareviews.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 09:08:42 2027 GMT
  host: prismareviews.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 09:08:41 2027 GMT
  host: api.prismareviews.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Prisma Reviews Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prisma Reviews, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prisma Reviews
provider_slug: prismareviews
slug: prismareviews-domain-security
source_filename: prismareviews-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prismareviews.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:08:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prismareviews.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:08:41 2027 GMT\n  hsts: null\ndomains:\n- domain: prismareviews.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prismareviews/security/prismareviews-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Reviews
- Software-as-a-Service
- GDPR
- Spain
---
