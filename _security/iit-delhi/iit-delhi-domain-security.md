---
api_specs:
- filename: iit-delhi-circulars-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Delhi Circulars API
  slug: iit-delhi-circulars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-delhi/openapi/iit-delhi-circulars-api-openapi.yml
- filename: iit-delhi-contact-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Delhi Contact API
  slug: iit-delhi-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-delhi/openapi/iit-delhi-contact-api-openapi.yml
- filename: iit-delhi-media-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Delhi Media API
  slug: iit-delhi-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-delhi/openapi/iit-delhi-media-api-openapi.yml
- filename: iit-delhi-news-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Delhi News API
  slug: iit-delhi-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-delhi/openapi/iit-delhi-news-api-openapi.yml
- filename: iit-delhi-pages-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Delhi Pages API
  slug: iit-delhi-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-delhi/openapi/iit-delhi-pages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 issuewild "globalsign.com"
  - 0 iodef "mailto:ciso@iitd.ac.in"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: iitd.ac.in
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  6 06:16:25 2027 GMT
  host: home.iitd.ac.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 06:16:25 2027 GMT
  host: idp.iitd.ac.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 06:16:25 2027 GMT
  host: ir.iitd.ac.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Indian Institute of Technology Delhi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indian Institute of Technology Delhi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Indian Institute of Technology Delhi
provider_slug: iit-delhi
slug: iit-delhi-domain-security
source_filename: iit-delhi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: home.iitd.ac.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idp.iitd.ac.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ir.iitd.ac.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:16:25 2027 GMT\n  hsts: null\ndomains:\n- domain: iitd.ac.in\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 iodef \"mailto:ciso@iitd.ac.in\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n\
  \  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iit-delhi/security/iit-delhi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Institute of Technology
- Research
- India
- Open Access
- Library
- Research Repository
- Identity Federation
---
