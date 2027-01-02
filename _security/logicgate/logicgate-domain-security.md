---
api_specs:
- filename: logicgate-access-audit-api-openapi.yml
  format: yaml
  label: LogicGate Access Audit API
  slug: logicgate-access-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-access-audit-api-openapi.yml
- filename: logicgate-application-api-openapi.yml
  format: yaml
  label: LogicGate Application API
  slug: logicgate-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-application-api-openapi.yml
- filename: logicgate-authentication-api-openapi.yml
  format: yaml
  label: LogicGate Authentication API
  slug: logicgate-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-authentication-api-openapi.yml
- filename: logicgate-edge-path-api-openapi.yml
  format: yaml
  label: LogicGate Edge Path API
  slug: logicgate-edge-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-edge-path-api-openapi.yml
- filename: logicgate-field-api-openapi.yml
  format: yaml
  label: LogicGate Field API
  slug: logicgate-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-field-api-openapi.yml
- filename: logicgate-next-path-api-openapi.yml
  format: yaml
  label: LogicGate Next Path API
  slug: logicgate-next-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-next-path-api-openapi.yml
- filename: logicgate-record-api-openapi.yml
  format: yaml
  label: LogicGate Record API
  slug: logicgate-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-record-api-openapi.yml
- filename: logicgate-redirect-path-api-openapi.yml
  format: yaml
  label: LogicGate Redirect Path API
  slug: logicgate-redirect-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-redirect-path-api-openapi.yml
- filename: logicgate-step-api-openapi.yml
  format: yaml
  label: LogicGate Step API
  slug: logicgate-step-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-step-api-openapi.yml
- filename: logicgate-workflow-api-openapi.yml
  format: yaml
  label: LogicGate Workflow API
  slug: logicgate-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-workflow-api-openapi.yml
- filename: logicgate-workflow-map-api-openapi.yml
  format: yaml
  label: LogicGate Workflow Map API
  slug: logicgate-workflow-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicgate/openapi/logicgate-workflow-map-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: logicgate.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 19:19:07 2027 GMT
  host: logicgate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 01:34:47 2027 GMT
  host: docs.logicgate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LogicGate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LogicGate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: LogicGate
provider_slug: logicgate
slug: logicgate-domain-security
source_filename: logicgate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: logicgate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:19:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.logicgate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 01:34:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: logicgate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/logicgate/security/logicgate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GRC
- Governance Risk and Compliance
- Risk Management
- Compliance
- Workflow Automation
- Audit
- No-Code
---
