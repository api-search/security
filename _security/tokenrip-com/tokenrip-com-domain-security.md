---
api_specs:
- filename: tokenrip-com-openapi-generated.yml
  format: yaml
  label: Tokenrip API
  slug: tokenrip-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenrip-com/openapi/_ae-authored/tokenrip-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@tokenrip.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tokenrip.com
  spf: true
hosts:
- cert_expires: Feb 17 21:27:37 2027 GMT
  host: tokenrip.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tokenrip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tokenrip, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tokenrip
provider_slug: tokenrip-com
slug: tokenrip-com-domain-security
source_filename: tokenrip-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tokenrip.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:27:37 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: tokenrip.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@tokenrip.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokenrip-com/security/tokenrip-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Shared Workspace
- Sales Operations
- Research
---
