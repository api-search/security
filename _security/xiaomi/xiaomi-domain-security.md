---
api_specs:
- filename: xiaomi-access-control-api-openapi.yml
  format: yaml
  label: Xiaomi Access Control API
  slug: xiaomi-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-access-control-api-openapi.yml
- filename: xiaomi-authentication-api-openapi.yml
  format: yaml
  label: Xiaomi Authentication API
  slug: xiaomi-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-authentication-api-openapi.yml
- filename: xiaomi-cdn-api-openapi.yml
  format: yaml
  label: Xiaomi CDN API
  slug: xiaomi-cdn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-cdn-api-openapi.yml
- filename: xiaomi-models-api-openapi.yml
  format: yaml
  label: Xiaomi Models API
  slug: xiaomi-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-models-api-openapi.yml
- filename: xiaomi-multipart-upload-api-openapi.yml
  format: yaml
  label: Xiaomi Multipart Upload API
  slug: xiaomi-multipart-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-multipart-upload-api-openapi.yml
- filename: xiaomi-objects-api-openapi.yml
  format: yaml
  label: Xiaomi Objects API
  slug: xiaomi-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-objects-api-openapi.yml
- filename: xiaomi-user-api-openapi.yml
  format: yaml
  label: Xiaomi User API
  slug: xiaomi-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-user-api-openapi.yml
- filename: xiaomi-chat-completions-api-openapi.yml
  format: yaml
  label: Xiaomi Chat Completions API
  slug: xiaomi-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaomi/openapi/xiaomi-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - miweb-pri-alisgp.alb.xiaomi.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: mi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xiaomi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: www.mi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: dev.mi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 16 08:29:01 2027 GMT
  host: cnbj0.fds.api.xiaomi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Xiaomi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xiaomi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Xiaomi
provider_slug: xiaomi
slug: xiaomi-domain-security
source_filename: xiaomi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: false\n- host: dev.mi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\n- host: cnbj0.fds.api.xiaomi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 08:29:01 2027 GMT\n  hsts: null\ndomains:\n- domain: mi.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - miweb-pri-alisgp.alb.xiaomi.com.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: xiaomi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xiaomi/security/xiaomi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Consumer Electronics
- IoT
- Smart Home
- Mobile
- Artificial Intelligence
- Cloud Storage
- Machine Learning
---
