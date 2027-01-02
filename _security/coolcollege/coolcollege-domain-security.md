---
api_specs:
- filename: coolcollege-default-api-openapi.yml
  format: yaml
  label: 酷学院 (Cool College) 学习 API
  slug: coolcollege-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolcollege/openapi/coolcollege-default-api-openapi.yml
- filename: coolcollege-pet-api-openapi.yml
  format: yaml
  label: 酷学院 (Cool College) pet API
  slug: coolcollege-pet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolcollege/openapi/coolcollege-pet-api-openapi.yml
- filename: coolcollege-thirdoa-api-openapi.yml
  format: yaml
  label: 酷学院 (Cool College) thirdoa API
  slug: coolcollege-thirdoa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolcollege/openapi/coolcollege-thirdoa-api-openapi.yml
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
  domain: coolcollege.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coolcollege.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.coolcollege.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: open.coolcollege.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: openapi.coolcollege.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 酷学院 (Cool College) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 酷学院 (Cool College), probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 酷学院 (Cool College)
provider_slug: coolcollege
slug: coolcollege-domain-security
source_filename: coolcollege-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coolcollege.com\n  https_record:\n    present: false\n  https: false\n- host: open.coolcollege.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\n- host: openapi.coolcollege.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coolcollege.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: coolcollege.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coolcollege/security/coolcollege-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Corporate Training
- E-Learning
- Talent Development
- Human Resources
- Software-as-a-Service
- LMS
- China
---
