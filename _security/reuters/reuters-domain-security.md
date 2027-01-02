---
api_specs:
- filename: reuters-authentication-api-openapi.yml
  format: yaml
  label: Reuters Authentication API
  slug: reuters-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reuters/openapi/reuters-authentication-api-openapi.yml
- filename: reuters-channels-api-openapi.yml
  format: yaml
  label: Reuters Channels API
  slug: reuters-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reuters/openapi/reuters-channels-api-openapi.yml
- filename: reuters-items-api-openapi.yml
  format: yaml
  label: Reuters Items API
  slug: reuters-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reuters/openapi/reuters-items-api-openapi.yml
- filename: reuters-search-api-openapi.yml
  format: yaml
  label: Reuters Search API
  slug: reuters-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reuters/openapi/reuters-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reuters.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reutersconnect.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: www.reuters.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: www.reutersconnect.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: rmb.reuters.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reuters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reuters, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reuters
provider_slug: reuters
slug: reuters-domain-security
source_filename: reuters-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reuters.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\n- host: www.reutersconnect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rmb.reuters.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: reuters.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: reutersconnect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reuters/security/reuters-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business
- Finance
- Journalism
- Media
- News
- Wire Service
---
