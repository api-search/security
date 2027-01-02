---
api_specs:
- filename: wefitter-app-api-openapi.yml
  format: yaml
  label: WeFitter App API
  slug: wefitter-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-app-api-openapi.yml
- filename: wefitter-challenge-api-openapi.yml
  format: yaml
  label: WeFitter Challenge API
  slug: wefitter-challenge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-challenge-api-openapi.yml
- filename: wefitter-connection-api-openapi.yml
  format: yaml
  label: WeFitter Connection API
  slug: wefitter-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-connection-api-openapi.yml
- filename: wefitter-insights-api-openapi.yml
  format: yaml
  label: WeFitter Insights API
  slug: wefitter-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-insights-api-openapi.yml
- filename: wefitter-loyalty-api-openapi.yml
  format: yaml
  label: WeFitter Loyalty API
  slug: wefitter-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-loyalty-api-openapi.yml
- filename: wefitter-notification-api-openapi.yml
  format: yaml
  label: WeFitter Notification API
  slug: wefitter-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-notification-api-openapi.yml
- filename: wefitter-profile-api-openapi.yml
  format: yaml
  label: WeFitter Profile API
  slug: wefitter-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-profile-api-openapi.yml
- filename: wefitter-team-api-openapi.yml
  format: yaml
  label: WeFitter Team API
  slug: wefitter-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-team-api-openapi.yml
- filename: wefitter-token-api-openapi.yml
  format: yaml
  label: WeFitter Token API
  slug: wefitter-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefitter/openapi/wefitter-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:caa@wftr.nl"
  - 0 issuewild "comodoca.com"
  - 0 issue "comodoca.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wefitter.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 19 07:47:12 2027 GMT
  host: wefitter.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 07:47:21 2027 GMT
  host: www.wefitter.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 07:46:05 2027 GMT
  host: api.wefitter.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WeFitter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WeFitter, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: WeFitter
provider_slug: wefitter
slug: wefitter-domain-security
source_filename: wefitter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wefitter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:47:12 2027 GMT\n  hsts: null\n- host: www.wefitter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:47:21 2027 GMT\n  hsts: null\n- host: api.wefitter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:46:05 2027 GMT\n  hsts: null\ndomains:\n- domain: wefitter.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:caa@wftr.nl\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wefitter/security/wefitter-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Health
- Fitness
- Wearables
- Health Data
- Wellbeing
- Gamification
- Digital Health
- Insurance
- Activity Tracking
---
