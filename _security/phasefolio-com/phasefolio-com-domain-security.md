---
api_specs:
- filename: phasefolio-com-openapi-generated.yml
  format: yaml
  label: PhaseFolio API
  slug: phasefolio-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phasefolio-com/openapi/_ae-authored/phasefolio-com-openapi-generated.yml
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
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: phasefolio.com
  spf: true
hosts:
- cert_expires: Dec 28 07:33:16 2026 GMT
  host: phasefolio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PhaseFolio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PhaseFolio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PhaseFolio
provider_slug: phasefolio-com
slug: phasefolio-com-domain-security
source_filename: phasefolio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phasefolio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 07:33:16 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: phasefolio.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phasefolio-com/security/phasefolio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Data
- Clinical Trials
- Platform
---
