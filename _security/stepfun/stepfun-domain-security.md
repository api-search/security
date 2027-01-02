---
api_specs:
- filename: stepfun-realtime-asyncapi.yml
  format: yaml
  label: StepFun Realtime API
  slug: realtime-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/stepfun/asyncapi/stepfun-realtime-asyncapi.yml
description: ''
domains:
- bimi: false
  caa:
  - redirect.stepfun.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: stepfun.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: www.stepfun.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: platform.stepfun.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.stepfun.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: StepFun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StepFun, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: StepFun
provider_slug: stepfun
slug: stepfun-domain-security
source_filename: stepfun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stepfun.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\n- host: platform.stepfun.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\n- host: api.stepfun.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: stepfun.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - redirect.stepfun.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stepfun/security/stepfun-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- LLM
- Multi-Modal
- Chat Completions
- Audio
- Speech
- Text-to-Speech
- Speech Recognition
- Image
- Real-Time
- Vector Stores
- China
---
