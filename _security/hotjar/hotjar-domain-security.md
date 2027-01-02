---
api_specs:
- filename: hotjar-authentication-api-openapi.yml
  format: yaml
  label: hotjar Authentication API
  slug: hotjar-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotjar/openapi/hotjar-authentication-api-openapi.yml
- filename: hotjar-survey-responses-api-openapi.yml
  format: yaml
  label: hotjar Survey Responses API
  slug: hotjar-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotjar/openapi/hotjar-survey-responses-api-openapi.yml
- filename: hotjar-surveys-api-openapi.yml
  format: yaml
  label: hotjar Surveys API
  slug: hotjar-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotjar/openapi/hotjar-surveys-api-openapi.yml
- filename: hotjar-user-lookup-api-openapi.yml
  format: yaml
  label: hotjar User Lookup API
  slug: hotjar-user-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotjar/openapi/hotjar-user-lookup-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hotjar.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Jun  9 15:57:53 2027 GMT
  host: hotjar.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:39:31 2027 GMT
  host: help.hotjar.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.hotjar.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hotjar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hotjar, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hotjar
provider_slug: hotjar
slug: hotjar-domain-security
source_filename: hotjar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hotjar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 15:57:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.hotjar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:39:31 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.hotjar.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: hotjar.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hotjar/security/hotjar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Surveys
- Tracking
- Personalization
- Segmentation
---
