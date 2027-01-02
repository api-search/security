---
api_specs:
- filename: odoo-common-api-openapi.yml
  format: yaml
  label: Odoo Common API
  slug: odoo-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odoo/openapi/odoo-common-api-openapi.yml
- filename: odoo-json-rpc-api-openapi.yml
  format: yaml
  label: Odoo JSON-RPC API
  slug: odoo-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odoo/openapi/odoo-json-rpc-api-openapi.yml
- filename: odoo-object-api-openapi.yml
  format: yaml
  label: Odoo Object API
  slug: odoo-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odoo/openapi/odoo-object-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:abuse@odoo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: odoo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 09:37:13 2027 GMT
  host: www.odoo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Odoo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Odoo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Odoo
provider_slug: odoo
slug: odoo-domain-security
source_filename: odoo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.odoo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:37:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: odoo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:abuse@odoo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odoo/security/odoo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Applications
- CRM
- ERP
- Open Source
- Accounting
---
