---
api_specs:
- filename: scrapybara-auth-states-api-openapi.yml
  format: yaml
  label: Scrapybara Auth States API
  slug: scrapybara-auth-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-auth-states-api-openapi.yml
- filename: scrapybara-browser-api-openapi.yml
  format: yaml
  label: Scrapybara Browser API
  slug: scrapybara-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-browser-api-openapi.yml
- filename: scrapybara-code-execution-api-openapi.yml
  format: yaml
  label: Scrapybara Code Execution API
  slug: scrapybara-code-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-code-execution-api-openapi.yml
- filename: scrapybara-computer-actions-api-openapi.yml
  format: yaml
  label: Scrapybara Computer Actions API
  slug: scrapybara-computer-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-computer-actions-api-openapi.yml
- filename: scrapybara-environment-api-openapi.yml
  format: yaml
  label: Scrapybara Environment API
  slug: scrapybara-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-environment-api-openapi.yml
- filename: scrapybara-filesystem-api-openapi.yml
  format: yaml
  label: Scrapybara Filesystem API
  slug: scrapybara-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-filesystem-api-openapi.yml
- filename: scrapybara-instances-api-openapi.yml
  format: yaml
  label: Scrapybara Instances API
  slug: scrapybara-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-instances-api-openapi.yml
- filename: scrapybara-notebook-api-openapi.yml
  format: yaml
  label: Scrapybara Notebook API
  slug: scrapybara-notebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapybara/openapi/scrapybara-notebook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scrapybara.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  3 13:21:06 2027 GMT
  host: scrapybara.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 16:33:44 2027 GMT
  host: docs.scrapybara.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:08:18 2027 GMT
  host: api.scrapybara.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Scrapybara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrapybara, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Scrapybara
provider_slug: scrapybara
slug: scrapybara-domain-security
source_filename: scrapybara-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrapybara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.scrapybara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:33:44 2027 GMT\n  hsts: null\n- host: api.scrapybara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:08:18 2027 GMT\n  hsts: null\ndomains:\n- domain: scrapybara.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapybara/security/scrapybara-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Virtual Desktops
- Computer Use
- Browser Automation
- Code Execution
---
