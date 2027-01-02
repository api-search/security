---
api_specs:
- filename: interhyp-commands-api-openapi.yml
  format: yaml
  label: Interhyp Commands API
  slug: interhyp-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-commands-api-openapi.yml
- filename: interhyp-documents-api-openapi.yml
  format: yaml
  label: Interhyp Documents API
  slug: interhyp-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-documents-api-openapi.yml
- filename: interhyp-financing-application-api-openapi.yml
  format: yaml
  label: Interhyp Financing Application API
  slug: interhyp-financing-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-financing-application-api-openapi.yml
- filename: interhyp-info-api-openapi.yml
  format: yaml
  label: Interhyp Info API
  slug: interhyp-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-info-api-openapi.yml
- filename: interhyp-logbook-api-openapi.yml
  format: yaml
  label: Interhyp Logbook API
  slug: interhyp-logbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-logbook-api-openapi.yml
- filename: interhyp-pre-submission-checks-api-openapi.yml
  format: yaml
  label: Interhyp Pre Submission Checks API
  slug: interhyp-pre-submission-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-pre-submission-checks-api-openapi.yml
- filename: interhyp-protocol-api-openapi.yml
  format: yaml
  label: Interhyp Protocol API
  slug: interhyp-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-protocol-api-openapi.yml
- filename: interhyp-submissions-api-openapi.yml
  format: yaml
  label: Interhyp Submissions API
  slug: interhyp-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interhyp/openapi/interhyp-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ehyphome.de
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: interhyp.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - stripe
  - twilio
hosts:
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: developer.ehyphome.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: api.interhyp.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: api-dev.ehyphome.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Interhyp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interhyp, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Interhyp
provider_slug: interhyp
slug: interhyp-domain-security
source_filename: interhyp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.ehyphome.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.interhyp.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\n- host: api-dev.ehyphome.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ehyphome.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: interhyp.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interhyp/security/interhyp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Mortgage
- Lending
- Baufinanzierung
- Real Estate
- Banking
- Germany
- API-First
---
