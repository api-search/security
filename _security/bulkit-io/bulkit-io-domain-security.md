---
api_specs:
- filename: bulkit-io-channels-api-openapi.yml
  format: yaml
  label: Bulkit Channels API
  slug: bulkit-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-channels-api-openapi.yml
- filename: bulkit-io-media-api-openapi.yml
  format: yaml
  label: Bulkit Media API
  slug: bulkit-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-media-api-openapi.yml
- filename: bulkit-io-platforms-api-openapi.yml
  format: yaml
  label: Bulkit Platforms API
  slug: bulkit-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-platforms-api-openapi.yml
- filename: bulkit-io-posts-api-openapi.yml
  format: yaml
  label: Bulkit Posts API
  slug: bulkit-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-posts-api-openapi.yml
- filename: bulkit-io-stats-api-openapi.yml
  format: yaml
  label: Bulkit Stats API
  slug: bulkit-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-stats-api-openapi.yml
- filename: bulkit-io-tags-api-openapi.yml
  format: yaml
  label: Bulkit Tags API
  slug: bulkit-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-tags-api-openapi.yml
- filename: bulkit-io-usage-api-openapi.yml
  format: yaml
  label: Bulkit Usage API
  slug: bulkit-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-usage-api-openapi.yml
- filename: bulkit-io-webhooks-api-openapi.yml
  format: yaml
  label: Bulkit Webhooks API
  slug: bulkit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bulkit.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 13 15:47:46 2027 GMT
  host: bulkit.io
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
name: Bulkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bulkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bulkit
provider_slug: bulkit-io
slug: bulkit-io-domain-security
source_filename: bulkit-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bulkit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:47:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bulkit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bulkit-io/security/bulkit-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Marketing
- Automation
---
