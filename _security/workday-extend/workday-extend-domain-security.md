---
api_specs:
- filename: workday-extend-app-configurations-api-openapi.yml
  format: yaml
  label: Workday Extend App Configurations API
  slug: workday-extend-app-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-app-configurations-api-openapi.yml
- filename: workday-extend-app-deployments-api-openapi.yml
  format: yaml
  label: Workday Extend App Deployments API
  slug: workday-extend-app-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-app-deployments-api-openapi.yml
- filename: workday-extend-app-versions-api-openapi.yml
  format: yaml
  label: Workday Extend App Versions API
  slug: workday-extend-app-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-app-versions-api-openapi.yml
- filename: workday-extend-apps-api-openapi.yml
  format: yaml
  label: Workday Extend Apps API
  slug: workday-extend-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-apps-api-openapi.yml
- filename: workday-extend-custom-object-definitions-api-openapi.yml
  format: yaml
  label: Workday Extend Custom Object Definitions API
  slug: workday-extend-custom-object-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-custom-object-definitions-api-openapi.yml
- filename: workday-extend-custom-object-fields-api-openapi.yml
  format: yaml
  label: Workday Extend Custom Object Fields API
  slug: workday-extend-custom-object-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-custom-object-fields-api-openapi.yml
- filename: workday-extend-custom-object-instances-api-openapi.yml
  format: yaml
  label: Workday Extend Custom Object Instances API
  slug: workday-extend-custom-object-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-custom-object-instances-api-openapi.yml
- filename: workday-extend-graph-query-api-openapi.yml
  format: yaml
  label: Workday Extend Graph Query API
  slug: workday-extend-graph-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-graph-query-api-openapi.yml
- filename: workday-extend-orchestration-executions-api-openapi.yml
  format: yaml
  label: Workday Extend Orchestration Executions API
  slug: workday-extend-orchestration-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-orchestration-executions-api-openapi.yml
- filename: workday-extend-orchestration-steps-api-openapi.yml
  format: yaml
  label: Workday Extend Orchestration Steps API
  slug: workday-extend-orchestration-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-orchestration-steps-api-openapi.yml
- filename: workday-extend-orchestration-triggers-api-openapi.yml
  format: yaml
  label: Workday Extend Orchestration Triggers API
  slug: workday-extend-orchestration-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-orchestration-triggers-api-openapi.yml
- filename: workday-extend-orchestrations-api-openapi.yml
  format: yaml
  label: Workday Extend Orchestrations API
  slug: workday-extend-orchestrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-orchestrations-api-openapi.yml
- filename: workday-extend-schema-introspection-api-openapi.yml
  format: yaml
  label: Workday Extend Schema Introspection API
  slug: workday-extend-schema-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-schema-introspection-api-openapi.yml
- filename: workday-extend-wql-query-api-openapi.yml
  format: yaml
  label: Workday Extend WQL Query API
  slug: workday-extend-wql-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-extend/openapi/workday-extend-wql-query-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workday.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - webex
hosts:
- cert_expires: Feb 26 04:12:15 2027 GMT
  host: developer.workday.com
  hsts: true
  hsts_max_age: 15638400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.workday.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:12:15 2027 GMT
  host: api.workday.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workday Extend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workday Extend, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workday Extend
provider_slug: workday-extend
slug: workday-extend-domain-security
source_filename: workday-extend-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:12:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15638400\n- host: www.workday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:12:15 2027 GMT\n  hsts: null\ndomains:\n- domain: workday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n\
  \  - slack\n  - stripe\n  - twilio\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workday-extend/security/workday-extend-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Custom Applications
- Enterprise
- Extensions
- HCM
- Integration
- Orchestration
- Platform-as-a-Service
---
