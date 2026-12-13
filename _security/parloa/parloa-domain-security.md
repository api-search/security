---
api_specs:
- filename: parloa-openapi-generated.yml
  format: yaml
  label: Parloa API
  slug: parloa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parloa/openapi/_ae-authored/parloa-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@parloa.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: parloa.com
  spf: true
hosts:
- cert_expires: Feb  8 04:33:49 2027 GMT
  host: www.parloa.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 15:52:23 2027 GMT
  host: docs.amp.parloa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Parloa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parloa, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Parloa
provider_slug: parloa
slug: parloa-domain-security
source_filename: parloa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parloa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:33:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.amp.parloa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:52:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: parloa.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@parloa.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parloa/security/parloa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agents
- Artificial Intelligence
- Call Center
- CCaaS
- Contact Center
- Conversational AI
- Customer Experience
- Generative AI
- Telephony
- Voice
---
