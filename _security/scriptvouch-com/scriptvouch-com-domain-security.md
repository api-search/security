---
api_specs:
- filename: scriptvouch-com-badge-api-openapi.yml
  format: yaml
  label: ScriptVouch Badge API
  slug: scriptvouch-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-badge-api-openapi.yml
- filename: scriptvouch-com-check-api-openapi.yml
  format: yaml
  label: ScriptVouch Check API
  slug: scriptvouch-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-check-api-openapi.yml
- filename: scriptvouch-com-diff-api-openapi.yml
  format: yaml
  label: ScriptVouch Diff API
  slug: scriptvouch-com-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-diff-api-openapi.yml
- filename: scriptvouch-com-scan-api-openapi.yml
  format: yaml
  label: ScriptVouch Scan API
  slug: scriptvouch-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-scan-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: scriptvouch.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 23:13:34 2027 GMT
  host: scriptvouch.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ScriptVouch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScriptVouch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ScriptVouch
provider_slug: scriptvouch-com
slug: scriptvouch-com-domain-security
source_filename: scriptvouch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scriptvouch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:13:34 2027 GMT\n  hsts: false\ndomains:\n- domain: scriptvouch.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scriptvouch-com/security/scriptvouch-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- PCI DSS
- Script Integrity
- Subresource Integrity
- Content Security Policy
- Security
- Compliance
- Payments
---
