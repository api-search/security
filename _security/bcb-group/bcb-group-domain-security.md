---
api_specs:
- filename: bcb-group-accounts-api-openapi.yml
  format: yaml
  label: BCB Group Accounts API
  slug: bcb-group-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-accounts-api-openapi.yml
- filename: bcb-group-authentication-api-openapi.yml
  format: yaml
  label: BCB Group Authentication API
  slug: bcb-group-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-authentication-api-openapi.yml
- filename: bcb-group-beneficiaries-api-openapi.yml
  format: yaml
  label: BCB Group Beneficiaries API
  slug: bcb-group-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-beneficiaries-api-openapi.yml
- filename: bcb-group-blinc-api-openapi.yml
  format: yaml
  label: BCB Group BLINC API
  slug: bcb-group-blinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-blinc-api-openapi.yml
- filename: bcb-group-notifications-api-openapi.yml
  format: yaml
  label: BCB Group Notifications API
  slug: bcb-group-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-notifications-api-openapi.yml
- filename: bcb-group-payments-api-openapi.yml
  format: yaml
  label: BCB Group Payments API
  slug: bcb-group-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-payments-api-openapi.yml
- filename: bcb-group-tools-api-openapi.yml
  format: yaml
  label: BCB Group Tools API
  slug: bcb-group-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-tools-api-openapi.yml
- filename: bcb-group-virtual-accounts-api-openapi.yml
  format: yaml
  label: BCB Group Virtual Accounts API
  slug: bcb-group-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcb-group/openapi/bcb-group-virtual-accounts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bcbgroup.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bcb.group
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Jan 26 00:15:55 2027 GMT
  host: bcbgroup.io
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
- cert_expires: Jan 26 16:53:59 2027 GMT
  host: docs.bcb.group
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
- cert_expires: Mar  8 19:06:57 2027 GMT
  host: api.bcb.group
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BCB Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BCB Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BCB Group
provider_slug: bcb-group
slug: bcb-group-domain-security
source_filename: bcb-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bcbgroup.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 00:15:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bcb.group\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:53:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bcb.group\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:06:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bcbgroup.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - atlassian\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bcb.group\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bcb-group/security/bcb-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Payments
- Banking
- Digital Assets
- Stablecoins
- Financial Services
- Fintech
---
