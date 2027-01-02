---
api_specs:
- filename: significo4530-app-user-api-openapi.yml
  format: yaml
  label: Significo App user API
  slug: significo4530-app-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-app-user-api-openapi.yml
- filename: significo4530-authentication-api-openapi.yml
  format: yaml
  label: Significo Authentication API
  slug: significo4530-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-authentication-api-openapi.yml
- filename: significo4530-feed-api-openapi.yml
  format: yaml
  label: Significo Feed API
  slug: significo4530-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-feed-api-openapi.yml
- filename: significo4530-metric-api-openapi.yml
  format: yaml
  label: Significo Metric API
  slug: significo4530-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-metric-api-openapi.yml
- filename: significo4530-questionnaire-api-openapi.yml
  format: yaml
  label: Significo Questionnaire API
  slug: significo4530-questionnaire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-questionnaire-api-openapi.yml
- filename: significo4530-recommendation-api-openapi.yml
  format: yaml
  label: Significo Recommendation API
  slug: significo4530-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-recommendation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: significo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 12:30:09 2027 GMT
  host: significo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Significo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Significo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Significo
provider_slug: significo4530
slug: significo4530-domain-security
source_filename: significo4530-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: significo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:30:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: significo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/significo4530/security/significo4530-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Digital Health
- Health Insurance
- Employee Wellbeing
- HR Technology
- Software Development
---
