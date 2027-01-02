---
api_specs:
- filename: ydb-qdrant-tech-agent-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Agent API
  slug: ydb-qdrant-tech-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-agent-api-openapi.yml
- filename: ydb-qdrant-tech-collections-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Collections API
  slug: ydb-qdrant-tech-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-collections-api-openapi.yml
- filename: ydb-qdrant-tech-discovery-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Discovery API
  slug: ydb-qdrant-tech-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-discovery-api-openapi.yml
- filename: ydb-qdrant-tech-feedback-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Feedback API
  slug: ydb-qdrant-tech-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-feedback-api-openapi.yml
- filename: ydb-qdrant-tech-mcp-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech MCP API
  slug: ydb-qdrant-tech-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-mcp-api-openapi.yml
- filename: ydb-qdrant-tech-pets-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Pets API
  slug: ydb-qdrant-tech-pets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-pets-api-openapi.yml
- filename: ydb-qdrant-tech-points-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Points API
  slug: ydb-qdrant-tech-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-points-api-openapi.yml
- filename: ydb-qdrant-tech-requests-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Requests API
  slug: ydb-qdrant-tech-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-requests-api-openapi.yml
- filename: ydb-qdrant-tech-service-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Service API
  slug: ydb-qdrant-tech-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-service-api-openapi.yml
- filename: ydb-qdrant-tech-submissions-api-openapi.yml
  format: yaml
  label: ydb-qdrant-tech Submissions API
  slug: ydb-qdrant-tech-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ydb-qdrant-tech/openapi/ydb-qdrant-tech-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ydb-qdrant.tech
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Jan 28 12:25:53 2027 GMT
  host: ydb-qdrant.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:26:03 2027 GMT
  host: gravity-ai.ydb-qdrant.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 18:40:30 2027 GMT
  host: pets.ydb-qdrant.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ydb-qdrant-tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ydb-qdrant-tech, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ydb-qdrant-tech
provider_slug: ydb-qdrant-tech
slug: ydb-qdrant-tech-domain-security
source_filename: ydb-qdrant-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ydb-qdrant.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:25:53 2027 GMT\n  hsts: false\n- host: gravity-ai.ydb-qdrant.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:26:03 2027 GMT\n  hsts: false\n- host: pets.ydb-qdrant.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:40:30 2027 GMT\n  hsts: false\ndomains:\n- domain: ydb-qdrant.tech\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ydb-qdrant-tech/security/ydb-qdrant-tech-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Vector Search
- Database
- YDB
- Qdrant
---
