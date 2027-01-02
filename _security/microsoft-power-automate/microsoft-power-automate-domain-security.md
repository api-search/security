---
api_specs:
- filename: microsoft-power-automate-connections-api-openapi.yml
  format: yaml
  label: Microsoft Power Automate Connections API
  slug: microsoft-power-automate-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-automate/openapi/microsoft-power-automate-connections-api-openapi.yml
- filename: microsoft-power-automate-connectors-api-openapi.yml
  format: yaml
  label: Microsoft Power Automate Connectors API
  slug: microsoft-power-automate-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-automate/openapi/microsoft-power-automate-connectors-api-openapi.yml
- filename: microsoft-power-automate-environments-api-openapi.yml
  format: yaml
  label: Microsoft Power Automate Environments API
  slug: microsoft-power-automate-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-automate/openapi/microsoft-power-automate-environments-api-openapi.yml
- filename: microsoft-power-automate-flow-permissions-api-openapi.yml
  format: yaml
  label: Microsoft Power Automate Flow Permissions API
  slug: microsoft-power-automate-flow-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-automate/openapi/microsoft-power-automate-flow-permissions-api-openapi.yml
- filename: microsoft-power-automate-flow-runs-api-openapi.yml
  format: yaml
  label: Microsoft Power Automate Flow Runs API
  slug: microsoft-power-automate-flow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-automate/openapi/microsoft-power-automate-flow-runs-api-openapi.yml
- filename: microsoft-power-automate-flows-api-openapi.yml
  format: yaml
  label: Microsoft Power Automate Flows API
  slug: microsoft-power-automate-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-automate/openapi/microsoft-power-automate-flows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: powerautomate.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 12:02:47 2027 GMT
  host: make.powerautomate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Power Automate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Power Automate, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Power Automate
provider_slug: microsoft-power-automate
slug: microsoft-power-automate-domain-security
source_filename: microsoft-power-automate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: make.powerautomate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:02:47 2027 GMT\n  hsts: null\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: powerautomate.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-power-automate/security/microsoft-power-automate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Business Process
- Integration
- Low-Code
- Microsoft
- Power Platform
- RPA
- Workflows
- Workflow Automation
---
