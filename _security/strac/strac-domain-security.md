---
api_specs:
- filename: strac-anonymize-api-openapi.yml
  format: yaml
  label: Strac Anonymize API
  slug: strac-anonymize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-anonymize-api-openapi.yml
- filename: strac-audit-log-api-openapi.yml
  format: yaml
  label: Strac Audit log API
  slug: strac-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audit-log-api-openapi.yml
- filename: strac-audits-api-openapi.yml
  format: yaml
  label: Strac Audits API
  slug: strac-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audits-api-openapi.yml
- filename: strac-controls-api-openapi.yml
  format: yaml
  label: Strac Controls API
  slug: strac-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-controls-api-openapi.yml
- filename: strac-data-security-risk-api-openapi.yml
  format: yaml
  label: Strac Data Security Risk API
  slug: strac-data-security-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-data-security-risk-api-openapi.yml
- filename: strac-detect-api-openapi.yml
  format: yaml
  label: Strac Detect API
  slug: strac-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-detect-api-openapi.yml
- filename: strac-document-api-openapi.yml
  format: yaml
  label: Strac Document API
  slug: strac-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-document-api-openapi.yml
- filename: strac-documents-api-openapi.yml
  format: yaml
  label: Strac Documents API
  slug: strac-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-documents-api-openapi.yml
- filename: strac-frameworks-api-openapi.yml
  format: yaml
  label: Strac Frameworks API
  slug: strac-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-frameworks-api-openapi.yml
- filename: strac-personnel-api-openapi.yml
  format: yaml
  label: Strac Personnel API
  slug: strac-personnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-personnel-api-openapi.yml
- filename: strac-policies-api-openapi.yml
  format: yaml
  label: Strac Policies API
  slug: strac-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-policies-api-openapi.yml
- filename: strac-proxy-api-openapi.yml
  format: yaml
  label: Strac Proxy API
  slug: strac-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-proxy-api-openapi.yml
- filename: strac-redact-api-openapi.yml
  format: yaml
  label: Strac Redact API
  slug: strac-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-redact-api-openapi.yml
- filename: strac-sftp-proxy-api-openapi.yml
  format: yaml
  label: Strac SFTP Proxy API
  slug: strac-sftp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-sftp-proxy-api-openapi.yml
- filename: strac-tests-api-openapi.yml
  format: yaml
  label: Strac Tests API
  slug: strac-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tests-api-openapi.yml
- filename: strac-token-api-openapi.yml
  format: yaml
  label: Strac Token API
  slug: strac-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-token-api-openapi.yml
- filename: strac-tokens-api-openapi.yml
  format: yaml
  label: Strac Tokens API
  slug: strac-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tokens-api-openapi.yml
- filename: strac-trust-portal-api-openapi.yml
  format: yaml
  label: Strac Trust portal API
  slug: strac-trust-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-trust-portal-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: strac.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Feb 10 23:43:23 2027 GMT
  host: www.strac.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Strac Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strac, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Strac
provider_slug: strac
slug: strac-domain-security
source_filename: strac-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.strac.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:43:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: strac.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strac/security/strac-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Loss Prevention
- Data Security
- Tokenization
- Redaction
- PII
- Compliance
- SOC 2
- AI Security
- MCP
---
