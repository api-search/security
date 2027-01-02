---
api_specs:
- filename: china-mobile-application-development-api-openapi.yml
  format: yaml
  label: China Mobile Application Development API
  slug: china-mobile-application-development-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/china-mobile/openapi/china-mobile-application-development-api-openapi.yml
- filename: china-mobile-device-management-api-openapi.yml
  format: yaml
  label: China Mobile Device Management API
  slug: china-mobile-device-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/china-mobile/openapi/china-mobile-device-management-api-openapi.yml
- filename: china-mobile-voice-call-service-api-openapi.yml
  format: yaml
  label: China Mobile Voice Call Service API
  slug: china-mobile-voice-call-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/china-mobile/openapi/china-mobile-voice-call-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: chinamobileltd.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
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
  domain: 10086.cn
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 00:54:37 2027 GMT
  host: www.chinamobileltd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr  1 08:39:04 2027 GMT
  host: dev.10086.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: open.iot.10086.cn
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: China Mobile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for China Mobile, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: China Mobile
provider_slug: china-mobile
slug: china-mobile-domain-security
source_filename: china-mobile-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chinamobileltd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 23 00:54:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.10086.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 08:39:04 2027 GMT\n  hsts: false\n- host: open.iot.10086.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: chinamobileltd.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: 10086.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n\
  \  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/china-mobile/security/china-mobile-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Telecommunications
- China
- Mobile Network Operator
- Network APIs
- CAMARA
- GSMA Open Gateway
- IoT
- 5G
- Broadband
- Quality on Demand
- Number Authentication
- Satellite
---
