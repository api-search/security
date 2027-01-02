---
api_specs:
- filename: affinity-auth-api-openapi.yml
  format: yaml
  label: Affinity Auth API
  slug: affinity-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-auth-api-openapi.yml
- filename: affinity-companies-api-openapi.yml
  format: yaml
  label: Affinity Companies API
  slug: affinity-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-companies-api-openapi.yml
- filename: affinity-companymerges-api-openapi.yml
  format: yaml
  label: Affinity Company Merges API
  slug: affinity-companymerges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-companymerges-api-openapi.yml
- filename: affinity-emails-api-openapi.yml
  format: yaml
  label: Affinity Emails API
  slug: affinity-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-emails-api-openapi.yml
- filename: affinity-lists-api-openapi.yml
  format: yaml
  label: Affinity Lists API
  slug: affinity-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-lists-api-openapi.yml
- filename: affinity-meetings-api-openapi.yml
  format: yaml
  label: Affinity Meetings API
  slug: affinity-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-meetings-api-openapi.yml
- filename: affinity-notes-api-openapi.yml
  format: yaml
  label: Affinity Notes API
  slug: affinity-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-notes-api-openapi.yml
- filename: affinity-opportunities-api-openapi.yml
  format: yaml
  label: Affinity Opportunities API
  slug: affinity-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-opportunities-api-openapi.yml
- filename: affinity-personmerges-api-openapi.yml
  format: yaml
  label: Affinity Person Merges API
  slug: affinity-personmerges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-personmerges-api-openapi.yml
- filename: affinity-persons-api-openapi.yml
  format: yaml
  label: Affinity Persons API
  slug: affinity-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinity/openapi/affinity-persons-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:infra@affinity.co"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: affinity.co
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - github
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 10 02:55:30 2027 GMT
  host: www.affinity.co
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
- cert_expires: Jan 26 16:10:19 2027 GMT
  host: api-docs.affinity.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: api.affinity.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Affinity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Affinity, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Affinity
provider_slug: affinity
slug: affinity-domain-security
source_filename: affinity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.affinity.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:55:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.affinity.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:10:19 2027 GMT\n  hsts: false\n- host: api.affinity.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: affinity.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:infra@affinity.co\"\n\
  \  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - github\n  - google\n  - microsoft\n  - notion\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affinity/security/affinity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Relationship Intelligence
- Private Equity
- Venture Capital
- Contacts
- Organization
- Opportunities
- Deal Management
---
