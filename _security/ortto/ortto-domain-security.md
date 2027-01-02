---
api_specs:
- filename: ortto-accounts-api-openapi.yml
  format: yaml
  label: Ortto Accounts API
  slug: ortto-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ortto/openapi/ortto-accounts-api-openapi.yml
- filename: ortto-activities-api-openapi.yml
  format: yaml
  label: Ortto Activities API
  slug: ortto-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ortto/openapi/ortto-activities-api-openapi.yml
- filename: ortto-campaigns-api-openapi.yml
  format: yaml
  label: Ortto Campaigns API
  slug: ortto-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ortto/openapi/ortto-campaigns-api-openapi.yml
- filename: ortto-people-api-openapi.yml
  format: yaml
  label: Ortto People API
  slug: ortto-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ortto/openapi/ortto-people-api-openapi.yml
- filename: ortto-tags-api-openapi.yml
  format: yaml
  label: Ortto Tags API
  slug: ortto-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ortto/openapi/ortto-tags-api-openapi.yml
- filename: ortto-transactional-api-openapi.yml
  format: yaml
  label: Ortto Transactional API
  slug: ortto-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ortto/openapi/ortto-transactional-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ortto.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - twilio
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ap3api.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: ortto.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 23:59:59 2027 GMT
  host: help.ortto.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: api.ap3api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ortto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ortto, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ortto
provider_slug: ortto
slug: ortto-domain-security
source_filename: ortto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ortto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.ortto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ap3api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ortto.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ap3api.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ortto/security/ortto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Marketing Automation
- CDP
- Customer Data Platform
- Analytics
- Email
- SMS
- Transactional Email
- Webhook
- MCP
- Push Notifications
---
