---
api_specs:
- filename: dp-ai-bohrium-mentor-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) AI 科学小导师 (bohrium-mentor) API
  slug: dp-ai-bohrium-mentor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-ai-bohrium-mentor-api-openapi.yml
- filename: dp-bohrium-dataset-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 数据集 (bohrium-dataset) API
  slug: dp-bohrium-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-dataset-api-openapi.yml
- filename: dp-bohrium-file-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 文件盘 (bohrium-file) API
  slug: dp-bohrium-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-file-api-openapi.yml
- filename: dp-bohrium-image-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 容器镜像 (bohrium-image) API
  slug: dp-bohrium-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-image-api-openapi.yml
- filename: dp-bohrium-job-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 计算任务 (bohrium-job) API
  slug: dp-bohrium-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-job-api-openapi.yml
- filename: dp-bohrium-knowledge-base-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 知识库 (bohrium-knowledge-base) API
  slug: dp-bohrium-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-knowledge-base-api-openapi.yml
- filename: dp-bohrium-lkm-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 大知识模型 (bohrium-lkm) API
  slug: dp-bohrium-lkm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-lkm-api-openapi.yml
- filename: dp-bohrium-node-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 开发节点 (bohrium-node) API
  slug: dp-bohrium-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-node-api-openapi.yml
- filename: dp-bohrium-paper-search-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 论文与专利搜索 (bohrium-paper-search) API
  slug: dp-bohrium-paper-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-paper-search-api-openapi.yml
- filename: dp-bohrium-project-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 项目管理 (bohrium-project) API
  slug: dp-bohrium-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-project-api-openapi.yml
- filename: dp-bohrium-scholar-search-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 学者搜索 (bohrium-scholar-search) API
  slug: dp-bohrium-scholar-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-scholar-search-api-openapi.yml
- filename: dp-bohrium-sciencepedia-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 科学百科 (bohrium-sciencepedia) API
  slug: dp-bohrium-sciencepedia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-sciencepedia-api-openapi.yml
- filename: dp-bohrium-tools-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 科学工具库 (bohrium-tools) API
  slug: dp-bohrium-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-tools-api-openapi.yml
- filename: dp-bohrium-web-search-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) 网页搜索 (bohrium-web-search) API
  slug: dp-bohrium-web-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-bohrium-web-search-api-openapi.yml
- filename: dp-pdf-bohrium-pdf-parser-api-openapi.yml
  format: yaml
  label: DP Technology (Bohrium) PDF 解析 (bohrium-pdf-parser) API
  slug: dp-pdf-bohrium-pdf-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dp/openapi/dp-pdf-bohrium-pdf-parser-api-openapi.yml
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
  domain: dp.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bohrium.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: dp.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: bohrium-doc.dp.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: open.bohrium.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DP Technology (Bohrium) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DP Technology (Bohrium), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DP Technology (Bohrium)
provider_slug: dp
slug: dp-domain-security
source_filename: dp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dp.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bohrium-doc.dp.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: false\n- host: open.bohrium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dp.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bohrium.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dp/security/dp-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- AI for Science
- Scientific Computing
- Molecular Simulation
- Drug Discovery
- Materials Science
- Research Cloud
- Machine Learning
- HPC
---
