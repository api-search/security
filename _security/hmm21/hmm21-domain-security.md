---
api_specs:
- filename: hmm21-arrival-notice-api-openapi.yml
  format: yaml
  label: HMM Arrival Notice API
  slug: hmm21-arrival-notice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmm21/openapi/hmm21-arrival-notice-api-openapi.yml
- filename: hmm21-bookings-api-openapi.yml
  format: yaml
  label: HMM Bookings API
  slug: hmm21-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmm21/openapi/hmm21-bookings-api-openapi.yml
- filename: hmm21-eblcompany-id-requests-api-openapi.yml
  format: yaml
  label: HMM Eblcompany Id Requests API
  slug: hmm21-eblcompany-id-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmm21/openapi/hmm21-eblcompany-id-requests-api-openapi.yml
- filename: hmm21-kr-nexawave-cert-file-api-openapi.yml
  format: yaml
  label: HMM KR NEXAWAVE CERT FILE API
  slug: hmm21-kr-nexawave-cert-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmm21/openapi/hmm21-kr-nexawave-cert-file-api-openapi.yml
- filename: hmm21-kr-nexawave-class-survey-api-openapi.yml
  format: yaml
  label: HMM KR NEXAWAVE CLASS SURVEY API
  slug: hmm21-kr-nexawave-class-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmm21/openapi/hmm21-kr-nexawave-class-survey-api-openapi.yml
- filename: hmm21-kr-nexawave-cms-pms-api-openapi.yml
  format: yaml
  label: HMM KR NEXAWAVE CMS PMS API
  slug: hmm21-kr-nexawave-cms-pms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hmm21/openapi/hmm21-kr-nexawave-cms-pms-api-openapi.yml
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
  domain: hmm21.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: www.hmm21.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 06:36:31 2027 GMT
  host: apiportal.hmm21.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May  8 06:36:31 2027 GMT
  host: apigw.hmm21.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HMM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HMM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HMM
provider_slug: hmm21
slug: hmm21-domain-security
source_filename: hmm21-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hmm21.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: null\n- host: apiportal.hmm21.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  8 06:36:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apigw.hmm21.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  8 06:36:31 2027 GMT\n  hsts: null\ndomains:\n- domain: hmm21.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hmm21/security/hmm21-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Shipping
- Logistics
- Container Shipping
- Maritime
- DCSA
- Supply Chain
---
