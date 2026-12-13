---
api_specs:
- filename: textmine-com-openapi-generated.yml
  format: yaml
  label: TextMine API
  slug: textmine-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmine-com/openapi/_ae-authored/textmine-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: textmine.com
  spf: true
hosts:
- cert_expires: Jan 29 00:14:26 2027 GMT
  host: textmine.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TextMine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TextMine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TextMine
provider_slug: textmine-com
slug: textmine-com-domain-security
source_filename: textmine-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: textmine.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:14:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: textmine.com\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/textmine-com/security/textmine-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Document Processing
- Financial Services
- Compliance
- Automation
---
