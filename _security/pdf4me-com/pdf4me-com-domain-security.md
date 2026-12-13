---
api_specs:
- filename: pdf4me-com-openapi-generated.yml
  format: yaml
  label: PDF4me API
  slug: pdf4me-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf4me-com/openapi/_ae-authored/pdf4me-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdf4me.com
  spf: true
hosts:
- cert_expires: Dec 28 12:22:23 2026 GMT
  host: pdf4me.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PDF4me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF4me, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PDF4me
provider_slug: pdf4me-com
slug: pdf4me-com-domain-security
source_filename: pdf4me-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdf4me.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 12:22:23 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pdf4me.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdf4me-com/security/pdf4me-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- Documents
- Automation
- Tools
---
