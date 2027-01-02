---
api_specs:
- filename: sheevook-com-account-api-openapi.yml
  format: yaml
  label: Sheevook Account API
  slug: sheevook-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-account-api-openapi.yml
- filename: sheevook-com-analytics-api-openapi.yml
  format: yaml
  label: Sheevook Analytics API
  slug: sheevook-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-analytics-api-openapi.yml
- filename: sheevook-com-content-api-openapi.yml
  format: yaml
  label: Sheevook Content API
  slug: sheevook-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-content-api-openapi.yml
- filename: sheevook-com-inbox-api-openapi.yml
  format: yaml
  label: Sheevook Inbox API
  slug: sheevook-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-inbox-api-openapi.yml
- filename: sheevook-com-media-api-openapi.yml
  format: yaml
  label: Sheevook Media API
  slug: sheevook-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-media-api-openapi.yml
- filename: sheevook-com-posts-api-openapi.yml
  format: yaml
  label: Sheevook Posts API
  slug: sheevook-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-posts-api-openapi.yml
- filename: sheevook-com-webhooks-api-openapi.yml
  format: yaml
  label: Sheevook Webhooks API
  slug: sheevook-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sheevook.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 10:43:48 2027 GMT
  host: sheevook.com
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
name: Sheevook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sheevook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Sheevook
provider_slug: sheevook-com
slug: sheevook-com-domain-security
source_filename: sheevook-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sheevook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:43:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sheevook.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sheevook-com/security/sheevook-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Marketing
- Software-as-a-Service
- Publishing
- Automation
---
