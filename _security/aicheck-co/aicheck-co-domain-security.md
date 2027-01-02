---
api_specs:
- filename: aicheck-co-openapi-generated.yml
  format: yaml
  label: AI Check API
  slug: aicheck-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicheck-co/openapi/_ae-authored/aicheck-co-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: aicheck.co
  spf: true
hosts:
- cert_expires: Feb 27 07:04:52 2027 GMT
  host: aicheck.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Check Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Check, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AI Check
provider_slug: aicheck-co
slug: aicheck-co-domain-security
source_filename: aicheck-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aicheck.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:04:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aicheck.co\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aicheck-co/security/aicheck-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Content Detection
- Text Analysis
- Document Processing
- REST API
---
