---
api_specs:
- filename: smartgenius-app-openapi-generated.yml
  format: yaml
  label: SmartGenius API
  slug: smartgenius-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartgenius-app/openapi/_ae-authored/smartgenius-app-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: smartgenius.app
  spf: false
hosts:
- cert_expires: Jan 26 04:52:19 2027 GMT
  host: smartgenius.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SmartGenius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartGenius, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SmartGenius
provider_slug: smartgenius-app
slug: smartgenius-app-domain-security
source_filename: smartgenius-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartgenius.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 04:52:19 2027 GMT\n  hsts: false\ndomains:\n- domain: smartgenius.app\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartgenius-app/security/smartgenius-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Social Media
- Automation
- Marketing
- Instagram
- Software-as-a-Service
---
