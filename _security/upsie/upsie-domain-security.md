---
api_specs:
- filename: upsie-authorization-api-openapi.yml
  format: yaml
  label: Upsie Authorization API
  slug: upsie-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-authorization-api-openapi.yml
- filename: upsie-repair-assignments-repairassignments-api-openapi.yml
  format: yaml
  label: Upsie Repair Assignments (/repairassignments) API
  slug: upsie-repair-assignments-repairassignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-assignments-repairassignments-api-openapi.yml
- filename: upsie-repair-categories-api-openapi.yml
  format: yaml
  label: Upsie Repair Categories API
  slug: upsie-repair-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-categories-api-openapi.yml
- filename: upsie-repair-item-templates-api-openapi.yml
  format: yaml
  label: Upsie Repair Item Templates API
  slug: upsie-repair-item-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-item-templates-api-openapi.yml
- filename: upsie-repair-items-repairitems-api-openapi.yml
  format: yaml
  label: Upsie Repair Items (/repairitems) API
  slug: upsie-repair-items-repairitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-items-repairitems-api-openapi.yml
- filename: upsie-repair-notes-api-openapi.yml
  format: yaml
  label: Upsie Repair Notes API
  slug: upsie-repair-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-notes-api-openapi.yml
- filename: upsie-repairs-repairs-api-openapi.yml
  format: yaml
  label: Upsie Repairs (/repairs) API
  slug: upsie-repairs-repairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repairs-repairs-api-openapi.yml
- filename: upsie-webhooks-api-openapi.yml
  format: yaml
  label: Upsie Webhooks API
  slug: upsie-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upsie.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - facebook
  - google
  - microsoft
- bimi: true
  caa:
  - 0 iodef "mailto:security@postman.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpostman.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 30 06:29:01 2027 GMT
  host: upsie.com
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
- cert_expires: Mar 12 03:55:46 2027 GMT
  host: documenter.getpostman.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 06:29:01 2027 GMT
  host: api.upsie.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Upsie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upsie, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Upsie
provider_slug: upsie
slug: upsie-domain-security
source_filename: upsie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upsie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:29:01 2027 GMT\n  hsts: false\n- host: documenter.getpostman.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:55:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.upsie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:29:01 2027 GMT\n  hsts: false\ndomains:\n- domain: upsie.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - ahrefs\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getpostman.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@postman.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upsie/security/upsie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Warranties
- Protection-Plans
- Consumer Electronics
- Repairs
- Insurance
---
