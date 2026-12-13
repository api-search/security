---
api_specs:
- filename: relvato-com-openapi-generated.yml
  format: yaml
  label: Relvato API
  slug: relvato-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relvato-com/openapi/_ae-authored/relvato-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: relvato.com
  spf: true
hosts:
- cert_expires: Dec 25 16:26:15 2026 GMT
  host: relvato.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Relvato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relvato, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Relvato
provider_slug: relvato-com
slug: relvato-com-domain-security
source_filename: relvato-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relvato.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 16:26:15 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: relvato.com\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relvato-com/security/relvato-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Monitoring
- Websites
- Automation
- DevOps
- Software-as-a-Service
---
