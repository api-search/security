---
api_specs:
- filename: liqaa-io-conversations-api-openapi.yml
  format: yaml
  label: LIQAA Conversations API
  slug: liqaa-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liqaa-io/openapi/liqaa-io-conversations-api-openapi.yml
- filename: liqaa-io-tokens-api-openapi.yml
  format: yaml
  label: LIQAA Tokens API
  slug: liqaa-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liqaa-io/openapi/liqaa-io-tokens-api-openapi.yml
- filename: liqaa-io-webhooks-api-openapi.yml
  format: yaml
  label: LIQAA Webhooks API
  slug: liqaa-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liqaa-io/openapi/liqaa-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:DIRECTION@takawen.dz"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: liqaa.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 04:27:06 2027 GMT
  host: liqaa.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 04:26:11 2027 GMT
  host: docs.liqaa.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LIQAA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LIQAA, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LIQAA
provider_slug: liqaa-io
slug: liqaa-io-domain-security
source_filename: liqaa-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: liqaa.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:27:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.liqaa.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:26:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: liqaa.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:DIRECTION@takawen.dz\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liqaa-io/security/liqaa-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Messaging
- SDK
- Real-Time
- Algeria
- Company
---
