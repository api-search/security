---
api_specs:
- filename: subimage-analysis-api-openapi.yml
  format: yaml
  label: Subimage Analysis API
  slug: subimage-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-analysis-api-openapi.yml
- filename: subimage-api-keys-api-openapi.yml
  format: yaml
  label: Subimage API Keys API
  slug: subimage-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-api-keys-api-openapi.yml
- filename: subimage-attack-path-api-openapi.yml
  format: yaml
  label: Subimage Attack Path API
  slug: subimage-attack-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-attack-path-api-openapi.yml
- filename: subimage-audit-api-openapi.yml
  format: yaml
  label: Subimage Audit API
  slug: subimage-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-audit-api-openapi.yml
- filename: subimage-configurations-api-openapi.yml
  format: yaml
  label: Subimage Configurations API
  slug: subimage-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-configurations-api-openapi.yml
- filename: subimage-credentials-api-openapi.yml
  format: yaml
  label: Subimage Credentials API
  slug: subimage-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-credentials-api-openapi.yml
- filename: subimage-destinations-api-openapi.yml
  format: yaml
  label: Subimage Destinations API
  slug: subimage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-destinations-api-openapi.yml
- filename: subimage-findings-api-openapi.yml
  format: yaml
  label: Subimage Findings API
  slug: subimage-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-findings-api-openapi.yml
- filename: subimage-inventory-api-openapi.yml
  format: yaml
  label: Subimage Inventory API
  slug: subimage-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-inventory-api-openapi.yml
- filename: subimage-issues-api-openapi.yml
  format: yaml
  label: Subimage Issues API
  slug: subimage-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-issues-api-openapi.yml
- filename: subimage-ontology-api-openapi.yml
  format: yaml
  label: Subimage Ontology API
  slug: subimage-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-ontology-api-openapi.yml
- filename: subimage-outposts-api-openapi.yml
  format: yaml
  label: Subimage Outposts API
  slug: subimage-outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-outposts-api-openapi.yml
- filename: subimage-ownership-api-openapi.yml
  format: yaml
  label: Subimage Ownership API
  slug: subimage-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-ownership-api-openapi.yml
- filename: subimage-query-api-openapi.yml
  format: yaml
  label: Subimage Query API
  slug: subimage-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-query-api-openapi.yml
- filename: subimage-scopes-api-openapi.yml
  format: yaml
  label: Subimage Scopes API
  slug: subimage-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-scopes-api-openapi.yml
- filename: subimage-search-api-openapi.yml
  format: yaml
  label: Subimage Search API
  slug: subimage-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-search-api-openapi.yml
- filename: subimage-tenant-api-openapi.yml
  format: yaml
  label: Subimage Tenant API
  slug: subimage-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-tenant-api-openapi.yml
- filename: subimage-vulnerabilities-api-openapi.yml
  format: yaml
  label: Subimage Vulnerabilities API
  slug: subimage-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: subimage.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jul  3 06:02:10 2027 GMT
  host: subimage.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Subimage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subimage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Subimage
provider_slug: subimage
slug: subimage-domain-security
source_filename: subimage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: subimage.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 06:02:10 2027 GMT\n  hsts: false\ndomains:\n- domain: subimage.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subimage/security/subimage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud Security
- Security Graph
- Attack Path Analysis
- Vulnerability Management
- CSPM
- Identity Security
- MCP
- Agent Skills
- Neo4j
---
