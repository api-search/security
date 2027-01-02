---
api_specs:
- filename: suanlinfang-cn-default-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 通用端点 API
  slug: suanlinfang-cn-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-default-api-openapi.yml
- filename: suanlinfang-cn-image-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 图片生成（Image） API
  slug: suanlinfang-cn-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-image-api-openapi.yml
- filename: suanlinfang-cn-stt-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 语音识别（STT） API
  slug: suanlinfang-cn-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-stt-api-openapi.yml
- filename: suanlinfang-cn-tts-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 语音合成（TTS） API
  slug: suanlinfang-cn-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-tts-api-openapi.yml
- filename: suanlinfang-cn-video-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 视频生成（Video） API
  slug: suanlinfang-cn-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-video-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: suanlinfang.cn
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: suanlinfang.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuanLinFang AI Capabilities Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuanLinFang AI Capabilities, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SuanLinFang AI Capabilities
provider_slug: suanlinfang-cn
slug: suanlinfang-cn-domain-security
source_filename: suanlinfang-cn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suanlinfang.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: suanlinfang.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suanlinfang-cn/security/suanlinfang-cn-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
