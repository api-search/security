---
api_specs:
- filename: itau-unibanco-accounts-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Accounts API
  slug: itau-unibanco-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-accounts-api-openapi.yml
- filename: itau-unibanco-channels-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Channels API
  slug: itau-unibanco-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-channels-api-openapi.yml
- filename: itau-unibanco-credit-cards-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Credit Cards API
  slug: itau-unibanco-credit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-credit-cards-api-openapi.yml
- filename: itau-unibanco-discovery-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Discovery API
  slug: itau-unibanco-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-discovery-api-openapi.yml
- filename: itau-unibanco-financings-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Financings API
  slug: itau-unibanco-financings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-financings-api-openapi.yml
- filename: itau-unibanco-invoice-financings-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Invoice Financings API
  slug: itau-unibanco-invoice-financings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-invoice-financings-api-openapi.yml
- filename: itau-unibanco-loans-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Loans API
  slug: itau-unibanco-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-loans-api-openapi.yml
- filename: itau-unibanco-unarranged-account-overdraft-api-openapi.yml
  format: yaml
  label: Itaú Unibanco Unarranged Account Overdraft API
  slug: itau-unibanco-unarranged-account-overdraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itau-unibanco/openapi/itau-unibanco-unarranged-account-overdraft-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: itau.com.br
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - globalsign
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: api.itau
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: www.itau.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: devportal.itau.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 18:41:23 2027 GMT
  host: api.itau
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Itaú Unibanco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Itaú Unibanco, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Itaú Unibanco
provider_slug: itau-unibanco
slug: itau-unibanco-domain-security
source_filename: itau-unibanco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.itau.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\n- host: devportal.itau.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\n- host: api.itau\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 18:41:23 2027 GMT\n  hsts: null\ndomains:\n- domain: itau.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: api.itau\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - globalsign\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itau-unibanco/security/itau-unibanco-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Banking
- Financial Services
- Payments
- Pix
- Open Finance
- Brazil
- Foreign Exchange
- Credit
---
