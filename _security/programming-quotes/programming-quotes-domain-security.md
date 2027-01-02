---
api_specs:
- filename: programming-quotes-authentication-api-openapi.yml
  format: yaml
  label: Programming Quotes Authentication API
  slug: programming-quotes-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programming-quotes/openapi/programming-quotes-authentication-api-openapi.yml
- filename: programming-quotes-quotes-api-openapi.yml
  format: yaml
  label: Programming Quotes API
  slug: programming-quotes-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programming-quotes/openapi/programming-quotes-quotes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azurewebsites.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: programming-quotes-api.azurewebsites.net
  https: false
  https_record:
    present: false
- cert_expires: Jan 29 11:46:09 2027 GMT
  host: programming-quotesapi.vercel.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.programming-quotes.onrender.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Programming Quotes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Programming Quotes, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Programming Quotes
provider_slug: programming-quotes
slug: programming-quotes-domain-security
source_filename: programming-quotes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: programming-quotes-api.azurewebsites.net\n  https_record:\n    present: false\n  https: false\n- host: programming-quotesapi.vercel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:46:09 2027 GMT\n  hsts: null\n- host: api.programming-quotes.onrender.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: azurewebsites.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vercel.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/programming-quotes/security/programming-quotes-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Personality
- Public APIs
- Open Source
- Quotes
- Programming
- Developer Tools
---
