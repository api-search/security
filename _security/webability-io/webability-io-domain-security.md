---
api_specs:
- filename: webability-io-forms-api-openapi.yml
  format: yaml
  label: WebAbility Forms API
  slug: webability-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webability-io/openapi/webability-io-forms-api-openapi.yml
- filename: webability-io-scans-api-openapi.yml
  format: yaml
  label: WebAbility Scans API
  slug: webability-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webability-io/openapi/webability-io-scans-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: webability.io
  spf: true
hosts:
- cert_expires: Feb  3 06:03:16 2027 GMT
  host: webability.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WebAbility Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebAbility, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: WebAbility
provider_slug: webability-io
slug: webability-io-domain-security
source_filename: webability-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webability.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:03:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: webability.io\n  dnssec: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webability-io/security/webability-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Accessibility
- Artificial Intelligence
- Compliance
- Software-as-a-Service
---
