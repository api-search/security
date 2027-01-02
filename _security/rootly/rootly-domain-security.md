---
api_specs:
- filename: rootly-alerts-api-openapi.yml
  format: yaml
  label: Rootly Alerts API
  slug: rootly-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootly/openapi/rootly-alerts-api-openapi.yml
- filename: rootly-escalation-policies-api-openapi.yml
  format: yaml
  label: Rootly Escalation Policies API
  slug: rootly-escalation-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootly/openapi/rootly-escalation-policies-api-openapi.yml
- filename: rootly-incidents-api-openapi.yml
  format: yaml
  label: Rootly Incidents API
  slug: rootly-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootly/openapi/rootly-incidents-api-openapi.yml
- filename: rootly-services-api-openapi.yml
  format: yaml
  label: Rootly Services API
  slug: rootly-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootly/openapi/rootly-services-api-openapi.yml
- filename: rootly-teams-api-openapi.yml
  format: yaml
  label: Rootly Teams API
  slug: rootly-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootly/openapi/rootly-teams-api-openapi.yml
- filename: rootly-users-api-openapi.yml
  format: yaml
  label: Rootly Users API
  slug: rootly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootly/openapi/rootly-users-api-openapi.yml
- filename: rootly-workflows-api-openapi.yml
  format: yaml
  label: Rootly Workflows API
  slug: rootly-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootly/openapi/rootly-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rootly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar  7 13:23:30 2027 GMT
  host: rootly.com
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
- cert_expires: Mar  1 12:55:52 2027 GMT
  host: api.rootly.com
  hsts: true
  hsts_max_age: 63072000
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
name: Rootly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rootly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Rootly
provider_slug: rootly
slug: rootly-domain-security
source_filename: rootly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rootly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:23:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rootly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 12:55:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rootly.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rootly/security/rootly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AIOps
- Incident Management
- Incident Response
---
