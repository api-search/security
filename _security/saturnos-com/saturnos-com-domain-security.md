---
api_specs:
- filename: saturnos-com-accounts-api-openapi.yml
  format: yaml
  label: Saturn Accounts API
  slug: saturnos-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-accounts-api-openapi.yml
- filename: saturnos-com-contacts-api-openapi.yml
  format: yaml
  label: Saturn Contacts API
  slug: saturnos-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-contacts-api-openapi.yml
- filename: saturnos-com-employees-api-openapi.yml
  format: yaml
  label: Saturn Employees API
  slug: saturnos-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-employees-api-openapi.yml
- filename: saturnos-com-meetingnotes-api-openapi.yml
  format: yaml
  label: Saturn Meeting Notes API
  slug: saturnos-com-meetingnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-meetingnotes-api-openapi.yml
- filename: saturnos-com-webhooks-api-openapi.yml
  format: yaml
  label: Saturn Webhooks API
  slug: saturnos-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saturnos.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.saturnos.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Saturn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saturn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Saturn
provider_slug: saturnos-com
slug: saturnos-com-domain-security
source_filename: saturnos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.saturnos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: saturnos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saturnos-com/security/saturnos-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Financial Advice
- Wealth Management
- Artificial Intelligence
- Meeting Notes
- Fintech
- CRM
- United Kingdom
---
