---
api_specs:
- filename: zenity-io-well-known-api-openapi.yml
  format: yaml
  label: Zenity .well Known API
  slug: zenity-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenity-io/openapi/zenity-io-well-known-api-openapi.yml
- filename: zenity-io-health-api-openapi.yml
  format: yaml
  label: Zenity Health API
  slug: zenity-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenity-io/openapi/zenity-io-health-api-openapi.yml
- filename: zenity-io-markdown-api-openapi.yml
  format: yaml
  label: Zenity Markdown API
  slug: zenity-io-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenity-io/openapi/zenity-io-markdown-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:CAA@zenity.io"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: zenity.io
  spf: true
hosts:
- cert_expires: Mar  6 09:49:01 2027 GMT
  host: zenity.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zenity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zenity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Zenity
provider_slug: zenity-io
slug: zenity-io-domain-security
source_filename: zenity-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zenity.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 09:49:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zenity.io\n  dnssec: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:CAA@zenity.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zenity-io/security/zenity-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Security
- AI Agents
- Governance
- Security
- Low-Code
- Copilot
---
