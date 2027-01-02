---
api_specs:
- filename: autophish-io-autopilot-api-openapi.yml
  format: yaml
  label: AutoPhish Autopilot API
  slug: autophish-io-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-autopilot-api-openapi.yml
- filename: autophish-io-campaigns-api-openapi.yml
  format: yaml
  label: AutoPhish Campaigns API
  slug: autophish-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-campaigns-api-openapi.yml
- filename: autophish-io-companies-api-openapi.yml
  format: yaml
  label: AutoPhish Companies API
  slug: autophish-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-companies-api-openapi.yml
- filename: autophish-io-company-api-openapi.yml
  format: yaml
  label: AutoPhish Company API
  slug: autophish-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-company-api-openapi.yml
- filename: autophish-io-directorysync-api-openapi.yml
  format: yaml
  label: AutoPhish Directory Sync API
  slug: autophish-io-directorysync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-directorysync-api-openapi.yml
- filename: autophish-io-domains-api-openapi.yml
  format: yaml
  label: AutoPhish Domains API
  slug: autophish-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-domains-api-openapi.yml
- filename: autophish-io-editor-api-openapi.yml
  format: yaml
  label: AutoPhish Editor API
  slug: autophish-io-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-editor-api-openapi.yml
- filename: autophish-io-executions-api-openapi.yml
  format: yaml
  label: AutoPhish Executions API
  slug: autophish-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-executions-api-openapi.yml
- filename: autophish-io-meta-api-openapi.yml
  format: yaml
  label: AutoPhish Meta API
  slug: autophish-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-meta-api-openapi.yml
- filename: autophish-io-phishing-api-openapi.yml
  format: yaml
  label: AutoPhish Phishing API
  slug: autophish-io-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-phishing-api-openapi.yml
- filename: autophish-io-reports-api-openapi.yml
  format: yaml
  label: AutoPhish Reports API
  slug: autophish-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-reports-api-openapi.yml
- filename: autophish-io-securityscans-api-openapi.yml
  format: yaml
  label: AutoPhish Security Scans API
  slug: autophish-io-securityscans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-securityscans-api-openapi.yml
- filename: autophish-io-targetlists-api-openapi.yml
  format: yaml
  label: AutoPhish Target Lists API
  slug: autophish-io-targetlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-targetlists-api-openapi.yml
- filename: autophish-io-team-api-openapi.yml
  format: yaml
  label: AutoPhish Team API
  slug: autophish-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-team-api-openapi.yml
- filename: autophish-io-audit-log-api-openapi.yml
  format: yaml
  label: AutoPhish Audit Log API
  slug: autophish-io-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-audit-log-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: autophish.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:24:46 2027 GMT
  host: autophish.io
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
name: AutoPhish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoPhish, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AutoPhish
provider_slug: autophish-io
slug: autophish-io-domain-security
source_filename: autophish-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autophish.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:24:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: autophish.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autophish-io/security/autophish-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security Awareness
- Phishing Simulation
- Cybersecurity
- Training
- MCP
- Email Security
---
