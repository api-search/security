---
api_specs:
- filename: pikasim-com-countries-api-openapi.yml
  format: yaml
  label: PikaSim Countries API
  slug: pikasim-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-countries-api-openapi.yml
- filename: pikasim-com-global-api-openapi.yml
  format: yaml
  label: PikaSim Global API
  slug: pikasim-com-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-global-api-openapi.yml
- filename: pikasim-com-packages-api-openapi.yml
  format: yaml
  label: PikaSim Packages API
  slug: pikasim-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-packages-api-openapi.yml
- filename: pikasim-com-regions-api-openapi.yml
  format: yaml
  label: PikaSim Regions API
  slug: pikasim-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-regions-api-openapi.yml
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
  domain: pikasim.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 12:58:52 2027 GMT
  host: pikasim.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PikaSim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PikaSim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PikaSim
provider_slug: pikasim-com
slug: pikasim-com-domain-security
source_filename: pikasim-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pikasim.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:58:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pikasim.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pikasim-com/security/pikasim-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Privacy
- eSIM
- Travel
- Anonymity
- Security
---
