---
api_specs:
- filename: zhipu-ai-agents-api-openapi.yml
  format: yaml
  label: Zhipu AI Agents API
  slug: zhipu-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhipu-ai/openapi/zhipu-ai-agents-api-openapi.yml
- filename: zhipu-ai-tools-api-api-openapi.yml
  format: yaml
  label: Zhipu AI Tools API
  slug: zhipu-ai-tools-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhipu-ai/openapi/zhipu-ai-tools-api-api-openapi.yml
- filename: zhipu-ai-paa-s-api-openapi.yml
  format: yaml
  label: Zhipu AI Paa S API
  slug: zhipu-ai-paa-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhipu-ai/openapi/zhipu-ai-paa-s-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zhipuai.cn
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: z.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: www.zhipuai.cn
  hsts: true
  hsts_max_age: 5184000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 14:27:51 2027 GMT
  host: docs.z.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: api.z.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zhipu AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zhipu AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zhipu AI
provider_slug: zhipu-ai
slug: zhipu-ai-domain-security
source_filename: zhipu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zhipuai.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 5184000\n- host: docs.z.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:27:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.z.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zhipuai.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: z.ai\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zhipu-ai/security/zhipu-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- GLM
- ChatGLM
- Multi-Modal
- Foundation Models
---
