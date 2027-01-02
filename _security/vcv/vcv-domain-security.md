---
api_specs:
- filename: vcv-chatbot-api-openapi.yml
  format: yaml
  label: VCV Chatbot API
  slug: vcv-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-chatbot-api-openapi.yml
- filename: vcv-companies-api-openapi.yml
  format: yaml
  label: VCV Companies API
  slug: vcv-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-companies-api-openapi.yml
- filename: vcv-countries-api-openapi.yml
  format: yaml
  label: VCV Countries API
  slug: vcv-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-countries-api-openapi.yml
- filename: vcv-enumeration-api-openapi.yml
  format: yaml
  label: VCV Enumeration API
  slug: vcv-enumeration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-enumeration-api-openapi.yml
- filename: vcv-integration-api-openapi.yml
  format: yaml
  label: VCV Integration API
  slug: vcv-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-integration-api-openapi.yml
- filename: vcv-interview-api-openapi.yml
  format: yaml
  label: VCV Interview API
  slug: vcv-interview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-interview-api-openapi.yml
- filename: vcv-invite-api-openapi.yml
  format: yaml
  label: VCV Invite API
  slug: vcv-invite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-invite-api-openapi.yml
- filename: vcv-languages-api-openapi.yml
  format: yaml
  label: VCV Languages API
  slug: vcv-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-languages-api-openapi.yml
- filename: vcv-limits-api-openapi.yml
  format: yaml
  label: VCV Limits API
  slug: vcv-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-limits-api-openapi.yml
- filename: vcv-response-api-openapi.yml
  format: yaml
  label: VCV Response API
  slug: vcv-response-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-response-api-openapi.yml
- filename: vcv-survey-api-openapi.yml
  format: yaml
  label: VCV Survey API
  slug: vcv-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-survey-api-openapi.yml
- filename: vcv-tags-api-openapi.yml
  format: yaml
  label: VCV Tags API
  slug: vcv-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-tags-api-openapi.yml
- filename: vcv-test-api-openapi.yml
  format: yaml
  label: VCV Test API
  slug: vcv-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-test-api-openapi.yml
- filename: vcv-users-api-openapi.yml
  format: yaml
  label: VCV Users API
  slug: vcv-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-users-api-openapi.yml
- filename: vcv-vacancy-api-openapi.yml
  format: yaml
  label: VCV Vacancy API
  slug: vcv-vacancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-vacancy-api-openapi.yml
- filename: vcv-videointerview-api-openapi.yml
  format: yaml
  label: VCV Videointerview API
  slug: vcv-videointerview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-videointerview-api-openapi.yml
- filename: vcv-webhook-api-openapi.yml
  format: yaml
  label: VCV Webhook API
  slug: vcv-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vcv/openapi/vcv-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vcv.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vcv.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: vcv.ai
  https: false
  https_record:
    present: false
- cert_expires: May 26 03:04:50 2027 GMT
  host: developer.vcv.ru
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 20:41:45 2027 GMT
  host: my.vcv.ai
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VCV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VCV, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: VCV
provider_slug: vcv
slug: vcv-domain-security
source_filename: vcv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vcv.ai\n  https_record:\n    present: false\n  https: false\n- host: developer.vcv.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 03:04:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: my.vcv.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:41:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: vcv.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vcv.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vcv/security/vcv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Recruiting
- Human Resources
- Video Interviews
- Talent Acquisition
- Hiring
- Assessment
---
