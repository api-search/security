---
api_specs:
- filename: qualtrics-automations-api-openapi.yml
  format: yaml
  label: Qualtrics Automations API
  slug: qualtrics-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualtrics/openapi/qualtrics-automations-api-openapi.yml
- filename: qualtrics-directories-api-openapi.yml
  format: yaml
  label: Qualtrics Directories API
  slug: qualtrics-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualtrics/openapi/qualtrics-directories-api-openapi.yml
- filename: qualtrics-distributions-api-openapi.yml
  format: yaml
  label: Qualtrics Distributions API
  slug: qualtrics-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualtrics/openapi/qualtrics-distributions-api-openapi.yml
- filename: qualtrics-file-api-openapi.yml
  format: yaml
  label: Qualtrics File API
  slug: qualtrics-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualtrics/openapi/qualtrics-file-api-openapi.yml
- filename: qualtrics-files-api-openapi.yml
  format: yaml
  label: Qualtrics Files API
  slug: qualtrics-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualtrics/openapi/qualtrics-files-api-openapi.yml
- filename: qualtrics-survey-definitions-api-openapi.yml
  format: yaml
  label: Qualtrics Survey Definitions API
  slug: qualtrics-survey-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualtrics/openapi/qualtrics-survey-definitions-api-openapi.yml
- filename: qualtrics-event-subscriptions-api-openapi.yml
  format: yaml
  label: Qualtrics Event Subscriptions API
  slug: qualtrics-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualtrics/openapi/qualtrics-event-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: qualtrics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - github
  - google
  - hubspot
  - microsoft
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: www.qualtrics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: api.qualtrics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: yourdatacenterid.qualtrics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qualtrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qualtrics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Qualtrics
provider_slug: qualtrics
slug: qualtrics-domain-security
source_filename: qualtrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qualtrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.qualtrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: yourdatacenterid.qualtrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qualtrics.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - github\n\
  \  - google\n  - hubspot\n  - microsoft\n  - postman\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qualtrics/security/qualtrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Experience Management
- Surveys
- Customer Experience
- Employee Experience
- Market Research
- XM
- REST API
---
