---
api_specs:
- filename: payer-all-api-openapi.yml
  format: yaml
  label: Payer All API
  slug: payer-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-all-api-openapi.yml
- filename: payer-audit-api-openapi.yml
  format: yaml
  label: Payer Audit API
  slug: payer-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-audit-api-openapi.yml
- filename: payer-changelog-api-openapi.yml
  format: yaml
  label: Payer Changelog API
  slug: payer-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-changelog-api-openapi.yml
- filename: payer-documentation-api-openapi.yml
  format: yaml
  label: Payer Documentation API
  slug: payer-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-documentation-api-openapi.yml
- filename: payer-events-api-openapi.yml
  format: yaml
  label: Payer Events API
  slug: payer-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-events-api-openapi.yml
- filename: payer-export-api-openapi.yml
  format: yaml
  label: Payer Export API
  slug: payer-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-export-api-openapi.yml
- filename: payer-invoices-api-openapi.yml
  format: yaml
  label: Payer Invoices API
  slug: payer-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-invoices-api-openapi.yml
- filename: payer-oauth2-api-openapi.yml
  format: yaml
  label: Payer Oauth2 API
  slug: payer-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-oauth2-api-openapi.yml
- filename: payer-orders-api-openapi.yml
  format: yaml
  label: Payer Orders API
  slug: payer-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-orders-api-openapi.yml
- filename: payer-page-api-openapi.yml
  format: yaml
  label: Payer Page API
  slug: payer-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-page-api-openapi.yml
- filename: payer-payer-api-api-openapi.yml
  format: yaml
  label: Payer Payer API
  slug: payer-payer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-payer-api-api-openapi.yml
- filename: payer-reader-access-api-openapi.yml
  format: yaml
  label: Payer Reader Access API
  slug: payer-reader-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-reader-access-api-openapi.yml
- filename: payer-reference-api-openapi.yml
  format: yaml
  label: Payer Reference API
  slug: payer-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-reference-api-openapi.yml
- filename: payer-search-api-openapi.yml
  format: yaml
  label: Payer Search API
  slug: payer-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-search-api-openapi.yml
- filename: payer-users-api-openapi.yml
  format: yaml
  label: Payer Users API
  slug: payer-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-users-api-openapi.yml
- filename: payer-version-api-openapi.yml
  format: yaml
  label: Payer Version API
  slug: payer-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payer/openapi/payer-version-api-openapi.yml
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
  domain: payer.eu
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: developerhub.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 23:04:00 2027 GMT
  host: payer.eu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 19:52:43 2027 GMT
  host: payerdocs.developerhub.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 12:49:32 2027 GMT
  host: b2b.payer.se
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Payer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payer, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Payer
provider_slug: payer
slug: payer-domain-security
source_filename: payer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payer.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:04:00 2027 GMT\n  hsts: false\n- host: payerdocs.developerhub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 19:52:43 2027 GMT\n  hsts: false\n- host: b2b.payer.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 12:49:32 2027 GMT\n  hsts: null\ndomains:\n- domain: payer.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: developerhub.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payer/security/payer-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- B2B
- Fintech
- Automation
---
