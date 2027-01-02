---
api_specs:
- filename: readyon-ai-attributes-api-openapi.yml
  format: yaml
  label: ReadyOn Attributes API
  slug: readyon-ai-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-attributes-api-openapi.yml
- filename: readyon-ai-authentication-api-openapi.yml
  format: yaml
  label: ReadyOn Authentication API
  slug: readyon-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-authentication-api-openapi.yml
- filename: readyon-ai-automated-scheduling-api-openapi.yml
  format: yaml
  label: ReadyOn Automated Scheduling API
  slug: readyon-ai-automated-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-automated-scheduling-api-openapi.yml
- filename: readyon-ai-hierarchies-api-openapi.yml
  format: yaml
  label: ReadyOn Hierarchies API
  slug: readyon-ai-hierarchies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-hierarchies-api-openapi.yml
- filename: readyon-ai-hierarchy-management-api-openapi.yml
  format: yaml
  label: ReadyOn Hierarchy Management API
  slug: readyon-ai-hierarchy-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-hierarchy-management-api-openapi.yml
- filename: readyon-ai-notifications-api-openapi.yml
  format: yaml
  label: ReadyOn Notifications API
  slug: readyon-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-notifications-api-openapi.yml
- filename: readyon-ai-reporting-api-openapi.yml
  format: yaml
  label: ReadyOn Reporting API
  slug: readyon-ai-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-reporting-api-openapi.yml
- filename: readyon-ai-robo-fill-scheduling-api-openapi.yml
  format: yaml
  label: ReadyOn Robo-Fill Scheduling API
  slug: readyon-ai-robo-fill-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-robo-fill-scheduling-api-openapi.yml
- filename: readyon-ai-schedules-api-openapi.yml
  format: yaml
  label: ReadyOn Schedules API
  slug: readyon-ai-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-schedules-api-openapi.yml
- filename: readyon-ai-shift-management-api-openapi.yml
  format: yaml
  label: ReadyOn Shift Management API
  slug: readyon-ai-shift-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-shift-management-api-openapi.yml
- filename: readyon-ai-workers-api-openapi.yml
  format: yaml
  label: ReadyOn Workers API
  slug: readyon-ai-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-workers-api-openapi.yml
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
  domain: readyon.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 25 17:23:05 2027 GMT
  host: www.readyon.ai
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
name: ReadyOn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReadyOn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ReadyOn
provider_slug: readyon-ai
slug: readyon-ai-domain-security
source_filename: readyon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.readyon.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:23:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: readyon.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/readyon-ai/security/readyon-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Workforce Management
- Scheduling
- Frontline Workforce
- Human Resources
- Labor Optimization
- Artificial Intelligence
- Shift Management
---
