---
api_specs:
- filename: bubble-action-api-openapi.yml
  format: yaml
  label: Bubble Action API
  slug: bubble-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubble/openapi/bubble-action-api-openapi.yml
- filename: bubble-context-api-openapi.yml
  format: yaml
  label: Bubble Context API
  slug: bubble-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubble/openapi/bubble-context-api-openapi.yml
- filename: bubble-element-api-openapi.yml
  format: yaml
  label: Bubble Element API
  slug: bubble-element-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubble/openapi/bubble-element-api-openapi.yml
- filename: bubble-thing-api-openapi.yml
  format: yaml
  label: Bubble Thing API
  slug: bubble-thing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubble/openapi/bubble-thing-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: bubble.io
  spf: true
hosts:
- cert_expires: Mar  7 20:31:35 2027 GMT
  host: bubble.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 26 11:17:24 2027 GMT
  host: manual.bubble.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bubble Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bubble, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bubble
provider_slug: bubble
slug: bubble-domain-security
source_filename: bubble-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bubble.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:31:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: manual.bubble.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:17:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bubble.io\n  dnssec: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bubble/security/bubble-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- No-Code
- Application Platform
- Database
- Workflow Automation
- Plugins
---
