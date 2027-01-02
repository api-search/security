---
api_specs:
- filename: besot-com-artists-api-openapi.yml
  format: yaml
  label: besot Artists API
  slug: besot-com-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-artists-api-openapi.yml
- filename: besot-com-categories-api-openapi.yml
  format: yaml
  label: besot Categories API
  slug: besot-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-categories-api-openapi.yml
- filename: besot-com-collections-api-openapi.yml
  format: yaml
  label: besot Collections API
  slug: besot-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-collections-api-openapi.yml
- filename: besot-com-designers-api-openapi.yml
  format: yaml
  label: besot Designers API
  slug: besot-com-designers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-designers-api-openapi.yml
- filename: besot-com-facets-api-openapi.yml
  format: yaml
  label: besot Facets API
  slug: besot-com-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-facets-api-openapi.yml
- filename: besot-com-networks-api-openapi.yml
  format: yaml
  label: besot Networks API
  slug: besot-com-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-networks-api-openapi.yml
- filename: besot-com-pieces-api-openapi.yml
  format: yaml
  label: besot Pieces API
  slug: besot-com-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-pieces-api-openapi.yml
- filename: besot-com-programs-api-openapi.yml
  format: yaml
  label: besot Programs API
  slug: besot-com-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-programs-api-openapi.yml
- filename: besot-com-search-api-openapi.yml
  format: yaml
  label: besot Search API
  slug: besot-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-search-api-openapi.yml
- filename: besot-com-stats-api-openapi.yml
  format: yaml
  label: besot Stats API
  slug: besot-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/besot-com/openapi/besot-com-stats-api-openapi.yml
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
  domain: besot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thebesot.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 23:33:59 2027 GMT
  host: besot.com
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
- cert_expires: Feb 20 04:06:31 2027 GMT
  host: thebesot.com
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
- cert_expires: Jan 16 21:35:44 2027 GMT
  host: bestaffiliateprograms.cc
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
name: besot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for besot, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: besot
provider_slug: besot-com
slug: besot-com-domain-security
source_filename: besot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: besot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:33:59 2027 GMT\n  hsts: false\n- host: thebesot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:06:31 2027 GMT\n  hsts: false\n- host: bestaffiliateprograms.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:35:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: besot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thebesot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/besot-com/security/besot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fashion
- Resale
- Catalog
- Fandom
- Clothing
---
