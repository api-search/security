---
api_specs:
- filename: wechat-webhooks-asyncapi.yml
  format: yaml
  label: WeChat Pay APIv3 (Direct-Connect Merchant)
  slug: wechat-pay-apiv3-direct-merchant
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/wechat/asyncapi/wechat-webhooks-asyncapi.yml
- filename: wechat-webhooks-asyncapi.yml
  format: yaml
  label: WeChat Official Accounts API
  slug: wechat-official-accounts-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/wechat/asyncapi/wechat-webhooks-asyncapi.yml
- filename: wechat-webhooks-asyncapi.yml
  format: yaml
  label: WeChat Work (WeCom) API
  slug: wechat-work-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/wechat/asyncapi/wechat-webhooks-asyncapi.yml
- filename: wechat-access-token-api-openapi.yml
  format: yaml
  label: WeChat Access Token API
  slug: wechat-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wechat/openapi/wechat-access-token-api-openapi.yml
- filename: wechat-login-api-openapi.yml
  format: yaml
  label: WeChat Login API
  slug: wechat-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wechat/openapi/wechat-login-api-openapi.yml
- filename: wechat-user-information-api-openapi.yml
  format: yaml
  label: WeChat User Information API
  slug: wechat-user-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wechat/openapi/wechat-user-information-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wechat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: www.wechat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: weixin.qq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: pay.weixin.qq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WeChat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WeChat, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WeChat
provider_slug: wechat
slug: wechat-domain-security
source_filename: wechat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wechat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\n- host: weixin.qq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\n- host: pay.weixin.qq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wechat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: qq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wechat/security/wechat-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Messaging
- Social
- Payments
- Mini Programs
- Mini Games
- Official Accounts
- Enterprise Communication
- Cloud Hosting
- Video
- Identity
- China
- Super App
- Tencent
---
