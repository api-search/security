---
api_specs:
- filename: ual-authentication-api-openapi.yml
  format: yaml
  label: Ualá Authentication API
  slug: ual-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ual/openapi/ual-authentication-api-openapi.yml
- filename: ual-orders-api-openapi.yml
  format: yaml
  label: Ualá Orders API
  slug: ual-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ual/openapi/ual-orders-api-openapi.yml
- filename: ual-refunds-api-openapi.yml
  format: yaml
  label: Ualá Refunds API
  slug: ual-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ual/openapi/ual-refunds-api-openapi.yml
- filename: ual-ual-bis-api-cobros-online-v2-api-openapi.yml
  format: yaml
  label: Ualá Bis API Cobros Online V2 API
  slug: ual-ual-bis-api-cobros-online-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ual/openapi/ual-ual-bis-api-cobros-online-v2-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uala.com.ar
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ualabis.com.ar
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Mar 17 16:08:28 2027 GMT
  host: www.uala.com.ar
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 15:31:14 2027 GMT
  host: developers.ualabis.com.ar
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 16:08:28 2027 GMT
  host: checkout.developers.ar.ua.la
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ualá Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ualá, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ualá
provider_slug: ual
slug: ual-domain-security
source_filename: ual-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uala.com.ar\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 16:08:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.ualabis.com.ar\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:31:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: checkout.developers.ar.ua.la\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 16:08:28 2027 GMT\n  hsts: null\ndomains:\n- domain: uala.com.ar\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ualabis.com.ar\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ual/security/ual-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Banking
- Neobank
- Checkout
- E-Commerce
- Argentina
- Mexico
---
