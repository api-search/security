---
api_specs:
- filename: hmrc-liabilities-api-openapi.yml
  format: yaml
  label: HMRC UK Tax Authority Liabilities API
  slug: hmrc-liabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmrc/openapi/hmrc-liabilities-api-openapi.yml
- filename: hmrc-obligations-api-openapi.yml
  format: yaml
  label: HMRC UK Tax Authority Obligations API
  slug: hmrc-obligations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmrc/openapi/hmrc-obligations-api-openapi.yml
- filename: hmrc-payments-api-openapi.yml
  format: yaml
  label: HMRC UK Tax Authority Payments API
  slug: hmrc-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmrc/openapi/hmrc-payments-api-openapi.yml
- filename: hmrc-returns-api-openapi.yml
  format: yaml
  label: HMRC UK Tax Authority Returns API
  slug: hmrc-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmrc/openapi/hmrc-returns-api-openapi.yml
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
  domain: hmrc.gov.uk
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - www-cdn.production.govuk.service.gov.uk.
  - www-gov-uk.map.fastly.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: www.gov.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: developer.service.hmrc.gov.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 09:51:10 2027 GMT
  host: www.gov.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: api.service.hmrc.gov.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HMRC UK Tax Authority Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HMRC UK Tax Authority, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HMRC UK Tax Authority
provider_slug: hmrc
slug: hmrc-domain-security
source_filename: hmrc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.service.hmrc.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 09:51:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.service.hmrc.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hmrc.gov.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: www.gov.uk\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - www-cdn.production.govuk.service.gov.uk.\n  - www-gov-uk.map.fastly.net.\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hmrc/security/hmrc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Making Tax Digital
- Regulatory
- Tax
- United Kingdom
---
