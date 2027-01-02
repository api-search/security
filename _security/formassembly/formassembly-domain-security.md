---
api_specs:
- filename: formassembly-aggregates-api-openapi.yml
  format: yaml
  label: FormAssembly Aggregates API
  slug: formassembly-aggregates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formassembly/openapi/formassembly-aggregates-api-openapi.yml
- filename: formassembly-connectors-api-openapi.yml
  format: yaml
  label: FormAssembly Connectors API
  slug: formassembly-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formassembly/openapi/formassembly-connectors-api-openapi.yml
- filename: formassembly-form-elements-api-openapi.yml
  format: yaml
  label: FormAssembly Form Elements API
  slug: formassembly-form-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formassembly/openapi/formassembly-form-elements-api-openapi.yml
- filename: formassembly-forms-api-openapi.yml
  format: yaml
  label: FormAssembly Forms API
  slug: formassembly-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formassembly/openapi/formassembly-forms-api-openapi.yml
- filename: formassembly-responses-api-openapi.yml
  format: yaml
  label: FormAssembly Responses API
  slug: formassembly-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formassembly/openapi/formassembly-responses-api-openapi.yml
- filename: formassembly-themes-api-openapi.yml
  format: yaml
  label: FormAssembly Themes API
  slug: formassembly-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formassembly/openapi/formassembly-themes-api-openapi.yml
- filename: formassembly-oauth2-api-openapi.yml
  format: yaml
  label: FormAssembly O Auth2 API
  slug: formassembly-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formassembly/openapi/formassembly-oauth2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: formassembly.com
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
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb  9 17:43:01 2027 GMT
  host: www.formassembly.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:08:07 2027 GMT
  host: help.formassembly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: app.formassembly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FormAssembly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FormAssembly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: FormAssembly
provider_slug: formassembly
slug: formassembly-domain-security
source_filename: formassembly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.formassembly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:43:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.formassembly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:08:07 2027 GMT\n  hsts: false\n- host: app.formassembly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: formassembly.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formassembly/security/formassembly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Forms
- Data Collection
- Salesforce
- Enterprise
- HIPAA
- Compliance
- Government
- FedRAMP
- Workflows
- E-Signature
---
