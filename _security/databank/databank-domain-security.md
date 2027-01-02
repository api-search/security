---
api_specs:
- filename: databank-portal-api-openapi.yml
  format: yaml
  label: DataBank Portal API
  slug: databank-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databank/openapi/databank-portal-api-openapi.yml
- filename: databank-ticket-events-api-openapi.yml
  format: yaml
  label: DataBank Ticket Events API
  slug: databank-ticket-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databank/openapi/databank-ticket-events-api-openapi.yml
- filename: databank-tickets-api-openapi.yml
  format: yaml
  label: DataBank Tickets API
  slug: databank-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databank/openapi/databank-tickets-api-openapi.yml
- filename: databank-user-identities-api-openapi.yml
  format: yaml
  label: DataBank User Identities API
  slug: databank-user-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databank/openapi/databank-user-identities-api-openapi.yml
- filename: databank-users-api-openapi.yml
  format: yaml
  label: DataBank Users API
  slug: databank-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databank/openapi/databank-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: databank.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: www.databank.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 06:28:18 2027 GMT
  host: api.databank.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DataBank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataBank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DataBank
provider_slug: databank
slug: databank-domain-security
source_filename: databank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.databank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\n- host: api.databank.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 06:28:18 2027 GMT\n  hsts: null\ndomains:\n- domain: databank.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/databank/security/databank-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Center
- Colocation
- Interconnection
- Cloud Services
- Compliance
- Managed Service
---
