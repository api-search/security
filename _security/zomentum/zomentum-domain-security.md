---
api_specs:
- filename: api-docs.zomentum.com
  format: yaml
  label: Zomentum API
  slug: zomentum-api
  spec_type: Postman
  url: https://api-docs.zomentum.com
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zomentum.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
  - postman
hosts:
- cert_expires: Jan 24 19:12:32 2027 GMT
  host: zomentum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 17:49:54 2027 GMT
  host: api-docs.zomentum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 01:01:31 2027 GMT
  host: api.zomentum.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zomentum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zomentum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zomentum
provider_slug: zomentum
slug: zomentum-domain-security
source_filename: zomentum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zomentum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:12:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.zomentum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:49:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.zomentum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 01:01:31 2027 GMT\n  hsts: null\ndomains:\n- domain: zomentum.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zomentum/security/zomentum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise
- MSP
- CRM
- Sales
- Proposals
- Payments
- Revenue Platform
- PSA Integration
---
