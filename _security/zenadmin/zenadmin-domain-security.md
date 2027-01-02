---
api_specs:
- filename: zenadmin-catalog-api-openapi.yml
  format: yaml
  label: ZenAdmin Catalog API
  slug: zenadmin-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenadmin/openapi/zenadmin-catalog-api-openapi.yml
- filename: zenadmin-context-api-openapi.yml
  format: yaml
  label: ZenAdmin Context API
  slug: zenadmin-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenadmin/openapi/zenadmin-context-api-openapi.yml
- filename: zenadmin-devices-api-openapi.yml
  format: yaml
  label: ZenAdmin Devices API
  slug: zenadmin-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenadmin/openapi/zenadmin-devices-api-openapi.yml
- filename: zenadmin-employees-api-openapi.yml
  format: yaml
  label: ZenAdmin Employees API
  slug: zenadmin-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenadmin/openapi/zenadmin-employees-api-openapi.yml
- filename: zenadmin-orders-api-openapi.yml
  format: yaml
  label: ZenAdmin Orders API
  slug: zenadmin-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenadmin/openapi/zenadmin-orders-api-openapi.yml
- filename: zenadmin-webhooks-api-openapi.yml
  format: yaml
  label: ZenAdmin Webhooks API
  slug: zenadmin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenadmin/openapi/zenadmin-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:caa@zenadmin.ai"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zenadmin.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 27 19:01:28 2027 GMT
  host: zenadmin.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 14:58:17 2027 GMT
  host: docs.zenadmin.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 14:58:17 2027 GMT
  host: console.zenadmin.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZenAdmin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZenAdmin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ZenAdmin
provider_slug: zenadmin
slug: zenadmin-domain-security
source_filename: zenadmin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zenadmin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:01:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.zenadmin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:58:17 2027 GMT\n  hsts: false\n- host: console.zenadmin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:58:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zenadmin.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:caa@zenadmin.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zenadmin/security/zenadmin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IT Management
- Device Management
- Mobile Device Management
- IT Asset Management
- SaaS Management
- IT Procurement
- Employee Lifecycle
- Webhook
---
