---
api_specs:
- filename: cyclesite-co-uk-mcp-api-api-openapi.yml
  format: yaml
  label: Cyclesite MCP API
  slug: cyclesite-co-uk-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclesite-co-uk/openapi/cyclesite-co-uk-mcp-api-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cyclesite.co.uk
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Feb 11 16:36:37 2027 GMT
  host: cyclesite.co.uk
  hsts: null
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
- cert_expires: Jan 22 04:50:44 2027 GMT
  host: www.cyclesite.co.uk
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cyclesite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cyclesite, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cyclesite
provider_slug: cyclesite-co-uk
slug: cyclesite-co-uk-domain-security
source_filename: cyclesite-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cyclesite.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:36:37 2027 GMT\n  hsts: null\n- host: www.cyclesite.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:50:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cyclesite.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - apple\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cyclesite-co-uk/security/cyclesite-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Bike Marketplace
- Used Bikes
- United Kingdom
- Marketplace
- Community
---
