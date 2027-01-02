---
api_specs:
- filename: fluidrecall-com-accounts-api-openapi.yml
  format: yaml
  label: Fluid Recall Accounts API
  slug: fluidrecall-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-accounts-api-openapi.yml
- filename: fluidrecall-com-admin-api-openapi.yml
  format: yaml
  label: Fluid Recall Admin API
  slug: fluidrecall-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-admin-api-openapi.yml
- filename: fluidrecall-com-agent-api-openapi.yml
  format: yaml
  label: Fluid Recall Agent API
  slug: fluidrecall-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-agent-api-openapi.yml
- filename: fluidrecall-com-bootstrap-api-openapi.yml
  format: yaml
  label: Fluid Recall Bootstrap API
  slug: fluidrecall-com-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-bootstrap-api-openapi.yml
- filename: fluidrecall-com-cards-api-openapi.yml
  format: yaml
  label: Fluid Recall Cards API
  slug: fluidrecall-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-cards-api-openapi.yml
- filename: fluidrecall-com-decks-api-openapi.yml
  format: yaml
  label: Fluid Recall Decks API
  slug: fluidrecall-com-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-decks-api-openapi.yml
- filename: fluidrecall-com-dev-api-openapi.yml
  format: yaml
  label: Fluid Recall Dev API
  slug: fluidrecall-com-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-dev-api-openapi.yml
- filename: fluidrecall-com-due-api-openapi.yml
  format: yaml
  label: Fluid Recall Due API
  slug: fluidrecall-com-due-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-due-api-openapi.yml
- filename: fluidrecall-com-export-api-openapi.yml
  format: yaml
  label: Fluid Recall Export API
  slug: fluidrecall-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-export-api-openapi.yml
- filename: fluidrecall-com-feedback-api-openapi.yml
  format: yaml
  label: Fluid Recall Feedback API
  slug: fluidrecall-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-feedback-api-openapi.yml
- filename: fluidrecall-com-mailboxes-api-openapi.yml
  format: yaml
  label: Fluid Recall Mailboxes API
  slug: fluidrecall-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-mailboxes-api-openapi.yml
- filename: fluidrecall-com-messages-api-openapi.yml
  format: yaml
  label: Fluid Recall Messages API
  slug: fluidrecall-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-messages-api-openapi.yml
- filename: fluidrecall-com-plan-api-openapi.yml
  format: yaml
  label: Fluid Recall Plan API
  slug: fluidrecall-com-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-plan-api-openapi.yml
- filename: fluidrecall-com-reviews-api-openapi.yml
  format: yaml
  label: Fluid Recall Reviews API
  slug: fluidrecall-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-reviews-api-openapi.yml
- filename: fluidrecall-com-settings-api-openapi.yml
  format: yaml
  label: Fluid Recall Settings API
  slug: fluidrecall-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-settings-api-openapi.yml
- filename: fluidrecall-com-tokens-api-openapi.yml
  format: yaml
  label: Fluid Recall Tokens API
  slug: fluidrecall-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fluidrecall.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 20:46:48 2027 GMT
  host: fluidrecall.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fluid Recall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fluid Recall, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fluid Recall
provider_slug: fluidrecall-com
slug: fluidrecall-com-domain-security
source_filename: fluidrecall-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fluidrecall.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 20:46:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fluidrecall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluidrecall-com/security/fluidrecall-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Education
- Free
- OpenAPI
- Recall
---
