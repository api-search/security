---
api_specs:
- filename: herdsecurity-io-audit-logs-api-openapi.yml
  format: yaml
  label: Herd Security Audit Logs API
  slug: herdsecurity-io-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-audit-logs-api-openapi.yml
- filename: herdsecurity-io-enrollments-api-openapi.yml
  format: yaml
  label: Herd Security Enrollments API
  slug: herdsecurity-io-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-enrollments-api-openapi.yml
- filename: herdsecurity-io-groups-api-openapi.yml
  format: yaml
  label: Herd Security Groups API
  slug: herdsecurity-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-groups-api-openapi.yml
- filename: herdsecurity-io-integration-evidence-api-openapi.yml
  format: yaml
  label: Herd Security Integration / Evidence API
  slug: herdsecurity-io-integration-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-integration-evidence-api-openapi.yml
- filename: herdsecurity-io-phishing-api-openapi.yml
  format: yaml
  label: Herd Security Phishing API
  slug: herdsecurity-io-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-phishing-api-openapi.yml
- filename: herdsecurity-io-points-api-openapi.yml
  format: yaml
  label: Herd Security Points API
  slug: herdsecurity-io-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-points-api-openapi.yml
- filename: herdsecurity-io-tags-api-openapi.yml
  format: yaml
  label: Herd Security Tags API
  slug: herdsecurity-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tags-api-openapi.yml
- filename: herdsecurity-io-tracks-api-openapi.yml
  format: yaml
  label: Herd Security Tracks API
  slug: herdsecurity-io-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tracks-api-openapi.yml
- filename: herdsecurity-io-trainings-api-openapi.yml
  format: yaml
  label: Herd Security Trainings API
  slug: herdsecurity-io-trainings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-trainings-api-openapi.yml
- filename: herdsecurity-io-users-api-openapi.yml
  format: yaml
  label: Herd Security Users API
  slug: herdsecurity-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:security@herdsecurity.io"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: herdsecurity.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 14:16:58 2027 GMT
  host: herdsecurity.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Herd Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Herd Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Herd Security
provider_slug: herdsecurity-io
slug: herdsecurity-io-domain-security
source_filename: herdsecurity-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: herdsecurity.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:16:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: herdsecurity.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:security@herdsecurity.io\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/herdsecurity-io/security/herdsecurity-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security Awareness Training
- Phishing Simulation
- Human Risk Management
- AI Governance
- Compliance
- MCP
- SCIM
---
