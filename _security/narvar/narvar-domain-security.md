---
api_specs:
- filename: narvar-orders-api-openapi.yml
  format: yaml
  label: Narvar Orders API
  slug: narvar-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narvar/openapi/narvar-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:info@narvar.com"
  - 0 issuewild "Digicert.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: narvar.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  2 20:06:21 2027 GMT
  host: corp.narvar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 18 07:42:05 2027 GMT
  host: support.narvar.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: api.narvar.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Narvar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Narvar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Narvar
provider_slug: narvar
slug: narvar-domain-security
source_filename: narvar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corp.narvar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:06:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.narvar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 07:42:05 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.narvar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: narvar.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:info@narvar.com\"\n  - 0 issuewild \"Digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/narvar/security/narvar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Post-Purchase
- Order Tracking
- Delivery Notifications
- Returns
- E-Commerce
- Shipments
- Customer Experience
---
