---
api_specs:
- filename: zippfeed-com-openapi-generated.yml
  format: yaml
  label: Zipp API
  slug: zippfeed-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippfeed-com/openapi/_ae-authored/zippfeed-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:deficlow@gmail.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zippfeed.com
  spf: true
hosts:
- cert_expires: Jan 15 17:25:57 2027 GMT
  host: zippfeed.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zipp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zipp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zipp
provider_slug: zippfeed-com
slug: zippfeed-com-domain-security
source_filename: zippfeed-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zippfeed.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 17:25:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zippfeed.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:deficlow@gmail.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zippfeed-com/security/zippfeed-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- News
- Market Intelligence
- Real-Time
- Company
---
