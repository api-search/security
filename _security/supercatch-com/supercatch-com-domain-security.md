---
api_specs:
- filename: supercatch-com-openapi-generated.yml
  format: yaml
  label: SuperCatch API
  slug: supercatch-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercatch-com/openapi/_ae-authored/supercatch-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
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
  domain: supercatch.com
  spf: true
hosts:
- cert_expires: Feb 20 02:37:25 2027 GMT
  host: supercatch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuperCatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperCatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SuperCatch
provider_slug: supercatch-com
slug: supercatch-com-domain-security
source_filename: supercatch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supercatch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:37:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: supercatch.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supercatch-com/security/supercatch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Marketplace
- Collectibles
- Trading Cards
- Artificial Intelligence
---
