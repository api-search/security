---
api_specs:
- filename: guntab-ffls-api-openapi.yml
  format: yaml
  label: GunTab FFLs API
  slug: guntab-ffls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guntab/openapi/guntab-ffls-api-openapi.yml
- filename: guntab-invoices-api-openapi.yml
  format: yaml
  label: GunTab Invoices API
  slug: guntab-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guntab/openapi/guntab-invoices-api-openapi.yml
- filename: guntab-users-api-openapi.yml
  format: yaml
  label: GunTab Users API
  slug: guntab-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guntab/openapi/guntab-users-api-openapi.yml
- filename: guntab-webhooks-api-openapi.yml
  format: yaml
  label: GunTab Webhooks API
  slug: guntab-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guntab/openapi/guntab-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: guntab.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 25 17:31:46 2027 GMT
  host: www.guntab.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 05:07:42 2027 GMT
  host: api.guntab.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GunTab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GunTab, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: GunTab
provider_slug: guntab
slug: guntab-domain-security
source_filename: guntab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guntab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:31:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.guntab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:07:42 2027 GMT\n  hsts: null\ndomains:\n- domain: guntab.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guntab/security/guntab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- E-Commerce
- Firearms
- Marketplace
- Payments
---
