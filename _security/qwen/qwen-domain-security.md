---
api_specs:
- filename: qwen-embeddings-api-openapi.yml
  format: yaml
  label: Qwen Embeddings API
  slug: qwen-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-embeddings-api-openapi.yml
- filename: qwen-compatible-mode-api-openapi.yml
  format: yaml
  label: Qwen Compatible Mode API
  slug: qwen-compatible-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-compatible-mode-api-openapi.yml
- filename: qwen-entitlement-api-openapi.yml
  format: yaml
  label: Qwen Entitlement API
  slug: qwen-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-entitlement-api-openapi.yml
- filename: qwen-health-api-openapi.yml
  format: yaml
  label: Qwen Health API
  slug: qwen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-health-api-openapi.yml
- filename: qwen-mcp-api-openapi.yml
  format: yaml
  label: Qwen MCP API
  slug: qwen-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-mcp-api-openapi.yml
- filename: qwen-oss-api-openapi.yml
  format: yaml
  label: Qwen Oss API
  slug: qwen-oss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-oss-api-openapi.yml
- filename: qwen-plugin-auth-api-openapi.yml
  format: yaml
  label: Qwen Plugin Auth API
  slug: qwen-plugin-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-auth-api-openapi.yml
- filename: qwen-plugin-hub-api-openapi.yml
  format: yaml
  label: Qwen Plugin Hub API
  slug: qwen-plugin-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-hub-api-openapi.yml
- filename: qwen-plugin-mcp-api-openapi.yml
  format: yaml
  label: Qwen Plugin Mcp API
  slug: qwen-plugin-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-mcp-api-openapi.yml
- filename: qwen-protocol-api-openapi.yml
  format: yaml
  label: Qwen Protocol API
  slug: qwen-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-protocol-api-openapi.yml
- filename: qwen-services-api-openapi.yml
  format: yaml
  label: Qwen Services API
  slug: qwen-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-services-api-openapi.yml
- filename: qwen-status-taobao-api-openapi.yml
  format: yaml
  label: Qwen Status.taobao API
  slug: qwen-status-taobao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-status-taobao-api-openapi.yml
- filename: qwen-tasks-api-openapi.yml
  format: yaml
  label: Qwen Tasks API
  slug: qwen-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-tasks-api-openapi.yml
- filename: qwen-chat-completions-api-openapi.yml
  format: yaml
  label: Qwen Chat Completions API
  slug: qwen-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-chat-completions-api-openapi.yml
- filename: qwen-models-api-openapi.yml
  format: yaml
  label: Qwen Models API
  slug: qwen-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-models-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 iodef "mailto:certificate-transparency@list.alibaba-inc.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qwen.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 iodef "mailto:certificate-transparency@list.alibaba-inc.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alibabacloud.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 31 02:36:11 2027 GMT
  host: qwen.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 02:31:25 2027 GMT
  host: www.alibabacloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 07:56:41 2027 GMT
  host: dashscope-intl.aliyuncs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qwen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qwen, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qwen
provider_slug: qwen
slug: qwen-domain-security
source_filename: qwen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qwen.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 02:36:11 2027 GMT\n  hsts: null\n- host: www.alibabacloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:31:25 2027 GMT\n  hsts: false\n- host: dashscope-intl.aliyuncs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 07:56:41 2027 GMT\n  hsts: null\ndomains:\n- domain: qwen.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 iodef \"mailto:certificate-transparency@list.alibaba-inc.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: alibabacloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:certificate-transparency@list.alibaba-inc.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qwen/security/qwen-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- Open Source
- Alibaba
- Multi-Modal
- Foundation Models
---
