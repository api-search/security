---
api_specs:
- filename: tributetech-authentication-api-openapi.yml
  format: yaml
  label: Tribute Technology Authentication API
  slug: tributetech-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tributetech/openapi/tributetech-authentication-api-openapi.yml
- filename: tributetech-obituaries-api-openapi.yml
  format: yaml
  label: Tribute Technology Obituaries API
  slug: tributetech-obituaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tributetech/openapi/tributetech-obituaries-api-openapi.yml
- filename: tributetech-serving-locations-api-openapi.yml
  format: yaml
  label: Tribute Technology Serving Locations API
  slug: tributetech-serving-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tributetech/openapi/tributetech-serving-locations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazonaws.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tributetech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tributecenteronline.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 23:15:20 2027 GMT
  host: www.tributetech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 05:41:39 2027 GMT
  host: api.tributecenteronline.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.demo.tributecenteronline.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tribute Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tribute Technology, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tribute Technology
provider_slug: tributetech
slug: tributetech-domain-security
source_filename: tributetech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tributetech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:15:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tributecenteronline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  4 05:41:39 2027 GMT\n  hsts: null\n- host: api.demo.tributecenteronline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tributetech.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tributecenteronline.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tributetech/security/tributetech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Funeral Technology
- Obituaries
- Memorials
- Funeral Homes
- E-Commerce
- Death Care
- Case Management
---
