---
api_specs:
- filename: postnext-io-account-api-openapi.yml
  format: yaml
  label: PostNext Account API
  slug: postnext-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-account-api-openapi.yml
- filename: postnext-io-analytics-api-openapi.yml
  format: yaml
  label: PostNext Analytics API
  slug: postnext-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-analytics-api-openapi.yml
- filename: postnext-io-connections-api-openapi.yml
  format: yaml
  label: PostNext Connections API
  slug: postnext-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-connections-api-openapi.yml
- filename: postnext-io-media-api-openapi.yml
  format: yaml
  label: PostNext Media API
  slug: postnext-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-media-api-openapi.yml
- filename: postnext-io-posts-api-openapi.yml
  format: yaml
  label: PostNext Posts API
  slug: postnext-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-posts-api-openapi.yml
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
  domain: postnext.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: postnext.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: api-app.postnext.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PostNext Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostNext, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PostNext
provider_slug: postnext-io
slug: postnext-io-domain-security
source_filename: postnext-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postnext.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api-app.postnext.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: postnext.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postnext-io/security/postnext-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Artificial Intelligence
- Scheduling
- Automation
---
