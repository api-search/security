---
api_specs:
- filename: wenshucha-com-openapi-generated.yml
  format: yaml
  label: 深圳星谱网络科技有限公司 API
  slug: wenshucha-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenshucha-com/openapi/_ae-authored/wenshucha-com-openapi-generated.yml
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
  domain: wenshucha.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 06:43:17 2027 GMT
  host: www.wenshucha.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 18:43:39 2027 GMT
  host: mcp.wenshucha.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 深圳星谱网络科技有限公司 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 深圳星谱网络科技有限公司, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 深圳星谱网络科技有限公司
provider_slug: wenshucha-com
slug: wenshucha-com-domain-security
source_filename: wenshucha-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wenshucha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:43:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.wenshucha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:43:39 2027 GMT\n  hsts: false\ndomains:\n- domain: wenshucha.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wenshucha-com/security/wenshucha-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Legal Tech
- Artificial Intelligence
- Data
- Search
- China
---
