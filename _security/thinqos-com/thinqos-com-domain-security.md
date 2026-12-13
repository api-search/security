---
api_specs:
- filename: thinqos-com-openapi-generated.yml
  format: yaml
  label: thinqOS API
  slug: thinqos-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinqos-com/openapi/_ae-authored/thinqos-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: thinqos.com
  spf: true
hosts:
- cert_expires: Jan 22 23:13:14 2027 GMT
  host: thinqos.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: thinqOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for thinqOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: thinqOS
provider_slug: thinqos-com
slug: thinqos-com-domain-security
source_filename: thinqos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thinqos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:13:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thinqos.com\n  dnssec: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thinqos-com/security/thinqos-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Platform
- Cognitive layer
- Digital agents
- AI-native business
---
