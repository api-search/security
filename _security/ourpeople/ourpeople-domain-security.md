---
api_specs:
- filename: ourpeople-authentication-api-openapi.yml
  format: yaml
  label: OurPeople Authentication API
  slug: ourpeople-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ourpeople/openapi/ourpeople-authentication-api-openapi.yml
- filename: ourpeople-broadcasts-api-openapi.yml
  format: yaml
  label: OurPeople Broadcasts API
  slug: ourpeople-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ourpeople/openapi/ourpeople-broadcasts-api-openapi.yml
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
  domain: ourpeople.com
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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ourpeople.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 16 22:55:18 2027 GMT
  host: developer.ourpeople.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 16:12:45 2027 GMT
  host: ourpeople.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: example-api.ourpeople.co
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OurPeople Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OurPeople, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OurPeople
provider_slug: ourpeople
slug: ourpeople-domain-security
source_filename: ourpeople-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.ourpeople.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 22:55:18 2027 GMT\n  hsts: false\n- host: ourpeople.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:12:45 2027 GMT\n  hsts: false\n- host: example-api.ourpeople.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ourpeople.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ourpeople.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ourpeople/security/ourpeople-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Communications
- Workforce
- Frontline
---
