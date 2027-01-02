---
api_specs:
- filename: processmaker-environment-variables-api-openapi.yml
  format: yaml
  label: ProcessMaker Environment Variables API
  slug: processmaker-environment-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-environment-variables-api-openapi.yml
- filename: processmaker-files-api-openapi.yml
  format: yaml
  label: ProcessMaker Files API
  slug: processmaker-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-files-api-openapi.yml
- filename: processmaker-groups-api-openapi.yml
  format: yaml
  label: ProcessMaker Groups API
  slug: processmaker-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-groups-api-openapi.yml
- filename: processmaker-notifications-api-openapi.yml
  format: yaml
  label: ProcessMaker Notifications API
  slug: processmaker-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-notifications-api-openapi.yml
- filename: processmaker-processes-api-openapi.yml
  format: yaml
  label: ProcessMaker Processes API
  slug: processmaker-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-processes-api-openapi.yml
- filename: processmaker-requests-api-openapi.yml
  format: yaml
  label: ProcessMaker Requests API
  slug: processmaker-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-requests-api-openapi.yml
- filename: processmaker-screens-api-openapi.yml
  format: yaml
  label: ProcessMaker Screens API
  slug: processmaker-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-screens-api-openapi.yml
- filename: processmaker-settings-api-openapi.yml
  format: yaml
  label: ProcessMaker Settings API
  slug: processmaker-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-settings-api-openapi.yml
- filename: processmaker-tasks-api-openapi.yml
  format: yaml
  label: ProcessMaker Tasks API
  slug: processmaker-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-tasks-api-openapi.yml
- filename: processmaker-users-api-openapi.yml
  format: yaml
  label: ProcessMaker Users API
  slug: processmaker-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/processmaker/openapi/processmaker-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:it-security@processmaker.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: processmaker.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - docusign
  - globalsign
  - google
  - microsoft
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitbook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar 10 06:35:09 2027 GMT
  host: www.processmaker.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: processmaker.gitbook.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ProcessMaker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProcessMaker, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ProcessMaker
provider_slug: processmaker
slug: processmaker-domain-security
source_filename: processmaker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.processmaker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:35:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: processmaker.gitbook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: processmaker.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:it-security@processmaker.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  -\
  \ twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/processmaker/security/processmaker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Process Management
- Workflow Automation
- BPMN 2.0
- Low-Code
- Intelligent Automation
- Process Design
- Case Management
- Task Management
- Enterprise Integration
---
