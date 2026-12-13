---
api_specs:
- filename: zoomfort-com-openapi-generated.yml
  format: yaml
  label: Zoomfort API
  slug: zoomfort-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomfort-com/openapi/_ae-authored/zoomfort-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@zoomfort.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zoomfort.com
  spf: true
hosts:
- cert_expires: Jan  8 18:54:10 2027 GMT
  host: zoomfort.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zoomfort Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoomfort, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoomfort
provider_slug: zoomfort-com
slug: zoomfort-com-domain-security
source_filename: zoomfort-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zoomfort.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 18:54:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zoomfort.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@zoomfort.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoomfort-com/security/zoomfort-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email
- Artificial Intelligence
- Inbox
- Automation
---
