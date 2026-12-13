---
api_specs:
- filename: whichtrim-com-advisories-api-openapi.yml
  format: yaml
  label: WhichTrim Advisories API
  slug: whichtrim-com-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-advisories-api-openapi.yml
- filename: whichtrim-com-bulletins-api-openapi.yml
  format: yaml
  label: WhichTrim Bulletins API
  slug: whichtrim-com-bulletins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-bulletins-api-openapi.yml
- filename: whichtrim-com-compare-api-openapi.yml
  format: yaml
  label: WhichTrim Compare API
  slug: whichtrim-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-compare-api-openapi.yml
- filename: whichtrim-com-grades-api-openapi.yml
  format: yaml
  label: WhichTrim Grades API
  slug: whichtrim-com-grades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-grades-api-openapi.yml
- filename: whichtrim-com-meta-api-openapi.yml
  format: yaml
  label: WhichTrim Meta API
  slug: whichtrim-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-meta-api-openapi.yml
- filename: whichtrim-com-recalls-api-openapi.yml
  format: yaml
  label: WhichTrim Recalls API
  slug: whichtrim-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-recalls-api-openapi.yml
- filename: whichtrim-com-trouble-codes-api-openapi.yml
  format: yaml
  label: WhichTrim Trouble codes API
  slug: whichtrim-com-trouble-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-trouble-codes-api-openapi.yml
- filename: whichtrim-com-vehicles-api-openapi.yml
  format: yaml
  label: WhichTrim Vehicles API
  slug: whichtrim-com-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-vehicles-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: whichtrim.com
  spf: true
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: whichtrim.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WhichTrim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WhichTrim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WhichTrim
provider_slug: whichtrim-com
slug: whichtrim-com-domain-security
source_filename: whichtrim-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whichtrim.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: whichtrim.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whichtrim-com/security/whichtrim-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Data
- VIN
- Recalls
---
