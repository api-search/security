---
api_specs:
- filename: qualgent-apps-api-openapi.yml
  format: yaml
  label: QualGent Apps API
  slug: qualgent-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-apps-api-openapi.yml
- filename: qualgent-bug-reports-api-openapi.yml
  format: yaml
  label: QualGent Bug Reports API
  slug: qualgent-bug-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-bug-reports-api-openapi.yml
- filename: qualgent-bugs-api-openapi.yml
  format: yaml
  label: QualGent Bugs API
  slug: qualgent-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-bugs-api-openapi.yml
- filename: qualgent-categories-api-openapi.yml
  format: yaml
  label: QualGent Categories API
  slug: qualgent-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-categories-api-openapi.yml
- filename: qualgent-credentials-api-openapi.yml
  format: yaml
  label: QualGent Credentials API
  slug: qualgent-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-credentials-api-openapi.yml
- filename: qualgent-jobs-api-openapi.yml
  format: yaml
  label: QualGent Jobs API
  slug: qualgent-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-jobs-api-openapi.yml
- filename: qualgent-missions-api-openapi.yml
  format: yaml
  label: QualGent Missions API
  slug: qualgent-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-missions-api-openapi.yml
- filename: qualgent-system-api-openapi.yml
  format: yaml
  label: QualGent System API
  slug: qualgent-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-system-api-openapi.yml
- filename: qualgent-test-cases-api-openapi.yml
  format: yaml
  label: QualGent Test Cases API
  slug: qualgent-test-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-test-cases-api-openapi.yml
- filename: qualgent-test-runs-api-openapi.yml
  format: yaml
  label: QualGent Test Runs API
  slug: qualgent-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-test-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qualgent.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 19:09:59 2027 GMT
  host: www.qualgent.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QualGent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QualGent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QualGent
provider_slug: qualgent
slug: qualgent-domain-security
source_filename: qualgent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qualgent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:09:59 2027 GMT\n  hsts: false\ndomains:\n- domain: qualgent.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qualgent/security/qualgent-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Mobile Testing
- Test Automation
- Quality Assurance
- Artificial Intelligence
- Computer Vision
- iOS
- Android
- Developer Tools
- MCP
---
