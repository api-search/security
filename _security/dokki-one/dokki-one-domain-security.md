---
api_specs:
- filename: dokki-one-account-api-openapi.yml
  format: yaml
  label: Dokki Account API
  slug: dokki-one-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-account-api-openapi.yml
- filename: dokki-one-agents-api-openapi.yml
  format: yaml
  label: Dokki Agents API
  slug: dokki-one-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-agents-api-openapi.yml
- filename: dokki-one-collaboration-api-openapi.yml
  format: yaml
  label: Dokki Collaboration API
  slug: dokki-one-collaboration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-collaboration-api-openapi.yml
- filename: dokki-one-core-api-openapi.yml
  format: yaml
  label: Dokki Core API
  slug: dokki-one-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-core-api-openapi.yml
- filename: dokki-one-organizations-api-openapi.yml
  format: yaml
  label: Dokki Organizations API
  slug: dokki-one-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-organizations-api-openapi.yml
- filename: dokki-one-publishing-api-openapi.yml
  format: yaml
  label: Dokki Publishing API
  slug: dokki-one-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-publishing-api-openapi.yml
- filename: dokki-one-resources-api-openapi.yml
  format: yaml
  label: Dokki Resources API
  slug: dokki-one-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-resources-api-openapi.yml
- filename: dokki-one-search-api-openapi.yml
  format: yaml
  label: Dokki Search API
  slug: dokki-one-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dokki.one
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 06:40:03 2027 GMT
  host: dokki.one
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dokki Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dokki, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Dokki
provider_slug: dokki-one
slug: dokki-one-domain-security
source_filename: dokki-one-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dokki.one\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:40:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dokki.one\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dokki-one/security/dokki-one-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Knowledge Management
- Documents
- Agents
- MCP
- Artificial Intelligence
- Productivity
- Workspace
- Publishing
- Search
- Singapore
---
