---
api_specs:
- filename: gofreight-api-openapi-generated.yml
  format: yaml
  label: GoFreight api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gofreight/openapi/_ae-authored/gofreight-api-openapi-generated.yml
- filename: gofreight-core-openapi-generated.yml
  format: yaml
  label: GoFreight core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gofreight/openapi/_ae-authored/gofreight-core-openapi-generated.yml
- filename: gofreight-webhooks-openapi-generated.yml
  format: yaml
  label: GoFreight webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gofreight/openapi/_ae-authored/gofreight-webhooks-openapi-generated.yml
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
  domain: gofreight.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gofreight.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 10 11:43:41 2027 GMT
  host: gofreight.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 15:41:19 2027 GMT
  host: developers.gofreight.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 00:48:46 2027 GMT
  host: api.core.gofreight.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GoFreight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoFreight, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GoFreight
provider_slug: gofreight
slug: gofreight-domain-security
source_filename: gofreight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gofreight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.gofreight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:41:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.core.gofreight.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 00:48:46 2027 GMT\n  hsts: null\ndomains:\n- domain: gofreight.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: gofreight.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gofreight/security/gofreight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Freight
- Logistics
- Software
- TMS
---
