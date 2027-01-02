---
api_specs:
- filename: acuity-brands-catalog-api-openapi.yml
  format: yaml
  label: acuity-brands Catalog API
  slug: acuity-brands-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuity-brands/openapi/acuity-brands-catalog-api-openapi.yml
- filename: acuity-brands-inventory-api-openapi.yml
  format: yaml
  label: acuity-brands Inventory API
  slug: acuity-brands-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuity-brands/openapi/acuity-brands-inventory-api-openapi.yml
- filename: acuity-brands-orders-api-openapi.yml
  format: yaml
  label: acuity-brands Orders API
  slug: acuity-brands-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuity-brands/openapi/acuity-brands-orders-api-openapi.yml
- filename: acuity-brands-web-pages-api-openapi.yml
  format: yaml
  label: Acuity Brands Web Pages API
  slug: acuity-brands-web-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuity-brands/openapi/acuity-brands-web-pages-api-openapi.yml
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
  domain: acuity-brands.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issuewild "entrust.net"
  - 0 issue "digicert.com"
  - 0 issuewild "godaddy.com"
  - 0 issue "entrust.net"
  - 0 iodef "mailto:informationsecurity@acuitybrands.com"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acuitybrands.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - twilio
hosts:
- cert_expires: Feb 11 21:22:12 2027 GMT
  host: www.acuity-brands.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: api-docs.acuitybrands.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.acuitybrands.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Acuity Brands Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acuity Brands, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Acuity Brands
provider_slug: acuity-brands
slug: acuity-brands-domain-security
source_filename: acuity-brands-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acuity-brands.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:22:12 2027 GMT\n  hsts: null\n- host: api-docs.acuitybrands.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\n- host: api.acuitybrands.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: acuity-brands.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: acuitybrands.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"entrust.net\"\n  - 0 issue \"digicert.com\"\
  \n  - 0 issuewild \"godaddy.com\"\n  - 0 issue \"entrust.net\"\n  - 0 iodef \"mailto:informationsecurity@acuitybrands.com\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acuity-brands/security/acuity-brands-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fortune 1000
---
