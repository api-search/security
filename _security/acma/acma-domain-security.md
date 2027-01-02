---
api_specs:
- filename: acma-access-areas-api-openapi.yml
  format: yaml
  label: ACMA Access areas API
  slug: acma-access-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acma/openapi/acma-access-areas-api-openapi.yml
- filename: acma-antennas-api-openapi.yml
  format: yaml
  label: ACMA Antennas API
  slug: acma-antennas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acma/openapi/acma-antennas-api-openapi.yml
- filename: acma-clients-api-openapi.yml
  format: yaml
  label: ACMA Clients API
  slug: acma-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acma/openapi/acma-clients-api-openapi.yml
- filename: acma-licence-categories-api-openapi.yml
  format: yaml
  label: ACMA Licence categories API
  slug: acma-licence-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acma/openapi/acma-licence-categories-api-openapi.yml
- filename: acma-licences-api-openapi.yml
  format: yaml
  label: ACMA Licences API
  slug: acma-licences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acma/openapi/acma-licences-api-openapi.yml
- filename: acma-registrations-api-openapi.yml
  format: yaml
  label: ACMA Registrations API
  slug: acma-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acma/openapi/acma-registrations-api-openapi.yml
- filename: acma-sites-api-openapi.yml
  format: yaml
  label: ACMA Sites API
  slug: acma-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acma/openapi/acma-sites-api-openapi.yml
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
  domain: acma.gov.au
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: donotcall.gov.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 20:22:22 2027 GMT
  host: www.acma.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: developer.acma.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: www.donotcall.gov.au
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
name: Australian Communications and Media Authority Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian Communications and Media Authority, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Australian Communications and Media Authority
provider_slug: acma
slug: acma-domain-security
source_filename: acma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acma.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:22:22 2027 GMT\n  hsts: null\n- host: developer.acma.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: null\n- host: www.donotcall.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acma.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: donotcall.gov.au\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acma/security/acma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Australia
- Regulator
- Spectrum
- Broadcasting
- Numbering
- Do Not Call Register
- Radio Communications
- Licensing
- Open Data
- Government
- SOAP
---
