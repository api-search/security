---
api_specs:
- filename: plerion-alerts-api-openapi.yml
  format: yaml
  label: Plerion Alerts API
  slug: plerion-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-alerts-api-openapi.yml
- filename: plerion-asset-groups-api-openapi.yml
  format: yaml
  label: Plerion Asset groups API
  slug: plerion-asset-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-asset-groups-api-openapi.yml
- filename: plerion-assets-api-openapi.yml
  format: yaml
  label: Plerion Assets API
  slug: plerion-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-assets-api-openapi.yml
- filename: plerion-audit-logs-api-openapi.yml
  format: yaml
  label: Plerion Audit logs API
  slug: plerion-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-audit-logs-api-openapi.yml
- filename: plerion-aws-integration-api-openapi.yml
  format: yaml
  label: Plerion AWS integration API
  slug: plerion-aws-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-aws-integration-api-openapi.yml
- filename: plerion-code-security-api-openapi.yml
  format: yaml
  label: Plerion Code security API
  slug: plerion-code-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-code-security-api-openapi.yml
- filename: plerion-compliance-frameworks-api-openapi.yml
  format: yaml
  label: Plerion Compliance frameworks API
  slug: plerion-compliance-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-compliance-frameworks-api-openapi.yml
- filename: plerion-findings-api-openapi.yml
  format: yaml
  label: Plerion Findings API
  slug: plerion-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-findings-api-openapi.yml
- filename: plerion-integrations-api-openapi.yml
  format: yaml
  label: Plerion Integrations API
  slug: plerion-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-integrations-api-openapi.yml
- filename: plerion-risks-api-openapi.yml
  format: yaml
  label: Plerion Risks API
  slug: plerion-risks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-risks-api-openapi.yml
- filename: plerion-tenant-api-openapi.yml
  format: yaml
  label: Plerion Tenant API
  slug: plerion-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-tenant-api-openapi.yml
- filename: plerion-vulnerabilities-api-openapi.yml
  format: yaml
  label: Plerion Vulnerabilities API
  slug: plerion-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-vulnerabilities-api-openapi.yml
- filename: plerion-well-architected-frameworks-api-openapi.yml
  format: yaml
  label: Plerion Well-Architected frameworks API
  slug: plerion-well-architected-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plerion/openapi/plerion-well-architected-frameworks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plerion.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  4 13:27:27 2027 GMT
  host: plerion.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 12:55:04 2027 GMT
  host: docs.plerion.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: au.api.plerion.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Plerion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plerion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Plerion
provider_slug: plerion
slug: plerion-domain-security
source_filename: plerion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plerion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:27:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.plerion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:55:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: au.api.plerion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: plerion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plerion/security/plerion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Cloud Security
- CSPM
- Cloud Workload Protection
- Vulnerability Management
- Compliance
- AI Security
- DevSecOps
---
