---
api_specs:
- filename: pylon-accounts-api-openapi.yml
  format: yaml
  label: Pylon Accounts API
  slug: pylon-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-accounts-api-openapi.yml
- filename: pylon-contacts-api-openapi.yml
  format: yaml
  label: Pylon Contacts API
  slug: pylon-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-contacts-api-openapi.yml
- filename: pylon-custom-fields-api-openapi.yml
  format: yaml
  label: Pylon Custom Fields API
  slug: pylon-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-custom-fields-api-openapi.yml
- filename: pylon-issues-api-openapi.yml
  format: yaml
  label: Pylon Issues API
  slug: pylon-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-issues-api-openapi.yml
- filename: pylon-knowledge-base-api-openapi.yml
  format: yaml
  label: Pylon Knowledge Base API
  slug: pylon-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-knowledge-base-api-openapi.yml
- filename: pylon-tags-api-openapi.yml
  format: yaml
  label: Pylon Tags API
  slug: pylon-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-tags-api-openapi.yml
- filename: pylon-tasks-api-openapi.yml
  format: yaml
  label: Pylon Tasks API
  slug: pylon-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-tasks-api-openapi.yml
- filename: pylon-teams-api-openapi.yml
  format: yaml
  label: Pylon Teams API
  slug: pylon-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-teams-api-openapi.yml
- filename: pylon-users-api-openapi.yml
  format: yaml
  label: Pylon Users API
  slug: pylon-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylon/openapi/pylon-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usepylon.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Mar  1 09:49:25 2027 GMT
  host: usepylon.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 13:16:54 2027 GMT
  host: docs.usepylon.com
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
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.usepylon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pylon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pylon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pylon
provider_slug: pylon
slug: pylon-domain-security
source_filename: pylon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usepylon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 09:49:25 2027 GMT\n  hsts: false\n- host: docs.usepylon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 13:16:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usepylon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: usepylon.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pylon/security/pylon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Service
- Customer Operations
- Ticketing
- Knowledge Base
- B2B
- Help Desk
---
