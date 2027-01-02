---
api_specs:
- filename: xipfax-com-faxes-api-openapi.yml
  format: yaml
  label: XipHub Inc Faxes API
  slug: xipfax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-faxes-api-openapi.yml
- filename: xipfax-com-offices-api-openapi.yml
  format: yaml
  label: XipHub Inc Offices API
  slug: xipfax-com-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-offices-api-openapi.yml
- filename: xipfax-com-plan-api-openapi.yml
  format: yaml
  label: XipHub Inc Plan API
  slug: xipfax-com-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-plan-api-openapi.yml
- filename: xipfax-com-quote-api-openapi.yml
  format: yaml
  label: XipHub Inc Quote API
  slug: xipfax-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-quote-api-openapi.yml
- filename: xipfax-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhook endpoints API
  slug: xipfax-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhook-endpoints-api-openapi.yml
- filename: xipfax-com-webhooks-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhooks API
  slug: xipfax-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhooks-api-openapi.yml
- filename: xipfax-com-draft-api-openapi.yml
  format: yaml
  label: XipHub Inc Draft API
  slug: xipfax-com-draft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-draft-api-openapi.yml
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
  domain: xipfax.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: May 21 00:50:02 2027 GMT
  host: xipfax.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 02:51:34 2027 GMT
  host: developer.xipfax.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 21 05:10:33 2027 GMT
  host: api.xipfax.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: XipHub Inc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XipHub Inc, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: XipHub Inc
provider_slug: xipfax-com
slug: xipfax-com-domain-security
source_filename: xipfax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xipfax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 00:50:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.xipfax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 02:51:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.xipfax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 05:10:33 2027 GMT\n  hsts: null\ndomains:\n- domain: xipfax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xipfax-com/security/xipfax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fax
- Online Fax
- Document Delivery
- IRS Fax Numbers
- AI Assistant
---
