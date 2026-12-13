---
api_specs:
- filename: tryspook-com-agent-api-openapi.yml
  format: yaml
  label: Spook Agent API
  slug: tryspook-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryspook-com/openapi/tryspook-com-agent-api-openapi.yml
- filename: tryspook-com-agent-public-api-openapi.yml
  format: yaml
  label: Spook Agent Public API
  slug: tryspook-com-agent-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryspook-com/openapi/tryspook-com-agent-public-api-openapi.yml
- filename: tryspook-com-free-tools-api-openapi.yml
  format: yaml
  label: Spook Free Tools API
  slug: tryspook-com-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryspook-com/openapi/tryspook-com-free-tools-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tryspook.com
  spf: false
hosts:
- cert_expires: Feb  5 22:36:10 2027 GMT
  host: tryspook.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Spook
provider_slug: tryspook-com
slug: tryspook-com-domain-security
source_filename: tryspook-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryspook.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:36:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tryspook.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryspook-com/security/tryspook-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- Automation
- Content
- Artificial Intelligence
- Marketing
- Small Business
---
