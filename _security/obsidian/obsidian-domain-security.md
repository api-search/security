---
api_specs:
- filename: obsidian-active-file-api-openapi.yml
  format: yaml
  label: Obsidian Active File API
  slug: obsidian-active-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-active-file-api-openapi.yml
- filename: obsidian-commands-api-openapi.yml
  format: yaml
  label: Obsidian Commands API
  slug: obsidian-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-commands-api-openapi.yml
- filename: obsidian-open-api-openapi.yml
  format: yaml
  label: Obsidian Open API
  slug: obsidian-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-open-api-openapi.yml
- filename: obsidian-periodic-notes-api-openapi.yml
  format: yaml
  label: Obsidian Periodic Notes API
  slug: obsidian-periodic-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-periodic-notes-api-openapi.yml
- filename: obsidian-search-api-openapi.yml
  format: yaml
  label: Obsidian Search API
  slug: obsidian-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-search-api-openapi.yml
- filename: obsidian-system-api-openapi.yml
  format: yaml
  label: Obsidian System API
  slug: obsidian-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-system-api-openapi.yml
- filename: obsidian-tags-api-openapi.yml
  format: yaml
  label: Obsidian Tags API
  slug: obsidian-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-tags-api-openapi.yml
- filename: obsidian-vault-directories-api-openapi.yml
  format: yaml
  label: Obsidian Vault Directories API
  slug: obsidian-vault-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-vault-directories-api-openapi.yml
- filename: obsidian-vault-files-api-openapi.yml
  format: yaml
  label: Obsidian Vault Files API
  slug: obsidian-vault-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidian/openapi/obsidian-vault-files-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: obsidian.md
  spf: true
hosts:
- cert_expires: Feb 21 19:38:01 2027 GMT
  host: obsidian.md
  hsts: true
  hsts_max_age: 7776000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 21 19:38:01 2027 GMT
  host: docs.obsidian.md
  hsts: true
  hsts_max_age: 7776000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Obsidian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Obsidian, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Obsidian
provider_slug: obsidian
slug: obsidian-domain-security
source_filename: obsidian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obsidian.md\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:38:01 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\n- host: docs.obsidian.md\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:38:01 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\ndomains:\n- domain: obsidian.md\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obsidian/security/obsidian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Productivity
- Knowledge Management
- Markdown
- Notes
- Local-First
---
