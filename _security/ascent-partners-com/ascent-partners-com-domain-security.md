---
api_specs:
- filename: mcp-tools.json
  format: json
  label: Valuation API
  slug: valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ascent-partners-com/openapi/mcp-tools.json
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ascent-partners.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 11 03:55:53 2027 GMT
  host: ascent-partners.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 11 03:55:53 2027 GMT
  host: intangible-valuation.ascent-partners.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ascent-partners-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ascent-partners-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ascent-partners-com
provider_slug: ascent-partners-com
slug: ascent-partners-com-domain-security
source_filename: ascent-partners-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ascent-partners.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 03:55:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: intangible-valuation.ascent-partners.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 03:55:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ascent-partners.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ascent-partners-com/security/ascent-partners-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Valuation
- Advisory
- Finance
- Technology
- Asia
---
