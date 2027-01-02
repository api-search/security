---
api_specs:
- filename: connells-branches-api-openapi.yml
  format: yaml
  label: Connells Group Branches API
  slug: connells-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connells/openapi/connells-branches-api-openapi.yml
- filename: connells-locations-api-openapi.yml
  format: yaml
  label: Connells Group Locations API
  slug: connells-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connells/openapi/connells-locations-api-openapi.yml
- filename: connells-people-api-openapi.yml
  format: yaml
  label: Connells Group People API
  slug: connells-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connells/openapi/connells-people-api-openapi.yml
- filename: connells-testimonials-api-openapi.yml
  format: yaml
  label: Connells Group Testimonials API
  slug: connells-testimonials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connells/openapi/connells-testimonials-api-openapi.yml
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
  domain: connellsgroup.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: connells.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
hosts:
- cert_expires: Jun  6 23:59:59 2027 GMT
  host: www.connellsgroup.co.uk
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 09:23:23 2027 GMT
  host: www.connells.co.uk
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: www.countrywide.co.uk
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
name: Connells Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Connells Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Connells Group
provider_slug: connells
slug: connells-domain-security
source_filename: connells-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.connellsgroup.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.connells.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:23:23 2027 GMT\n  hsts: null\n- host: www.countrywide.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: connellsgroup.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: connells.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/connells/security/connells-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- United Kingdom
- Property Listings
- Brokerage
- Estate Agency
- Rentals
- Valuation
- Conveyancing
- Mortgage
- Property Management
- Auctions
- PropTech
---
