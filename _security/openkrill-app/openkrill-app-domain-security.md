---
api_specs:
- filename: openkrill-app-openapi-generated.yml
  format: yaml
  label: openkrill-app API
  slug: openkrill-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openkrill-app/openapi/_ae-authored/openkrill-app-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:support@openkrill.app"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dnssec: true
  domain: openkrill.app
  spf: true
hosts:
- cert_expires: Jan 19 05:59:47 2027 GMT
  host: openkrill.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: openkrill-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for openkrill-app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: openkrill-app
provider_slug: openkrill-app
slug: openkrill-app-domain-security
source_filename: openkrill-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openkrill.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:59:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openkrill.app\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:support@openkrill.app\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/openkrill-app/security/openkrill-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Marine Biology
- Data Analytics
- Environmental Research
- Open Data
---
