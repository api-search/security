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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pikasim.com
  spf: true
hosts:
- cert_expires: Jan 27 12:58:52 2027 GMT
  host: pikasim.com
  hsts: true
  hsts_max_age: 31536000
  https: true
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
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pikasim.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:58:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pikasim.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pikasim-com/security/pikasim-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Privacy
- eSIM
- Travel
- Anonymity
- Security
---
