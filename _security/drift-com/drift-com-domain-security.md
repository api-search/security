---
api_specs:
- filename: drift-com-accounts-api-openapi.yml
  format: yaml
  label: Drift Accounts API
  slug: drift-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-accounts-api-openapi.yml
- filename: drift-com-app-admin-api-openapi.yml
  format: yaml
  label: Drift App Admin API
  slug: drift-com-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-app-admin-api-openapi.yml
- filename: drift-com-contacts-api-openapi.yml
  format: yaml
  label: Drift Contacts API
  slug: drift-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-contacts-api-openapi.yml
- filename: drift-com-conversations-and-messages-api-openapi.yml
  format: yaml
  label: Drift Conversations and Messages API
  slug: drift-com-conversations-and-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-conversations-and-messages-api-openapi.yml
- filename: drift-com-data-privacy-api-openapi.yml
  format: yaml
  label: Drift Data Privacy API
  slug: drift-com-data-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-data-privacy-api-openapi.yml
- filename: drift-com-playbooks-api-openapi.yml
  format: yaml
  label: Drift Playbooks API
  slug: drift-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-playbooks-api-openapi.yml
- filename: drift-com-scim-api-api-openapi.yml
  format: yaml
  label: Drift SCIM API
  slug: drift-com-scim-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-scim-api-api-openapi.yml
- filename: drift-com-teams-api-openapi.yml
  format: yaml
  label: Drift Teams API
  slug: drift-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-teams-api-openapi.yml
- filename: drift-com-users-api-openapi.yml
  format: yaml
  label: Drift Users API
  slug: drift-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-users-api-openapi.yml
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
  domain: drift.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - zoom
hosts:
- cert_expires: Jan 23 14:48:32 2027 GMT
  host: www.drift.com
  hsts: false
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
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: app.drift.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 14:02:24 2027 GMT
  host: devdocs.drift.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Drift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Drift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Drift
provider_slug: drift-com
slug: drift-com-domain-security
source_filename: drift-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.drift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:48:32 2027 GMT\n  hsts: false\n- host: app.drift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: devdocs.drift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:02:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: drift.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drift-com/security/drift-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Conversational Marketing
- Chatbots
- Sales
- Messaging
- Customer Engagement
- Revenue Orchestration
- AI Chat
- Conversational AI
---
