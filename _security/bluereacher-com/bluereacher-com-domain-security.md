---
api_specs:
- filename: bluereacher-com-openapi.yml
  format: yaml
  label: Blue Reacher API
  slug: blue-reacher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluereacher-com/openapi/bluereacher-com-openapi.yml
- filename: bluereacher-com-legacy-openapi.yml
  format: yaml
  label: Blue Reacher Agent API (MCP surface)
  slug: blue-reacher-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluereacher-com/openapi/bluereacher-com-legacy-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: bluereacher.com
  spf: true
hosts:
- cert_expires: Feb 23 01:36:25 2027 GMT
  host: bluereacher.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blue Reacher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Reacher, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Blue Reacher
provider_slug: bluereacher-com
slug: bluereacher-com-domain-security
source_filename: bluereacher-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bluereacher.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 01:36:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bluereacher.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bluereacher-com/security/bluereacher-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Messaging
- I Message
- SMS
- Sales
- CRM
- MCP
---
