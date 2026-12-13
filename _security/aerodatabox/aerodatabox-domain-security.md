---
api_specs:
- filename: aerodatabox-aircraft-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Aircraft API
  slug: aerodatabox-aircraft-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-aircraft-api-api-openapi.yml
- filename: aerodatabox-airport-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Airport API
  slug: aerodatabox-airport-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-airport-api-api-openapi.yml
- filename: aerodatabox-flight-alert-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Flight Alert API
  slug: aerodatabox-flight-alert-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-flight-alert-api-api-openapi.yml
- filename: aerodatabox-flight-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Flight API
  slug: aerodatabox-flight-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-flight-api-api-openapi.yml
- filename: aerodatabox-healthcheck-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Healthcheck API
  slug: aerodatabox-healthcheck-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-healthcheck-api-api-openapi.yml
- filename: aerodatabox-industry-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Industry API
  slug: aerodatabox-industry-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-industry-api-api-openapi.yml
- filename: aerodatabox-miscellaneous-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Miscellaneous API
  slug: aerodatabox-miscellaneous-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-miscellaneous-api-api-openapi.yml
- filename: aerodatabox-statistical-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Statistical API
  slug: aerodatabox-statistical-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-statistical-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: aerodatabox.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: api.market
  spf: true
hosts:
- cert_expires: Mar  5 13:37:40 2027 GMT
  host: www.aerodatabox.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  5 13:37:40 2027 GMT
  host: doc.aerodatabox.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 03:46:31 2027 GMT
  host: prod.api.market
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AeroDataBox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AeroDataBox, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AeroDataBox
provider_slug: aerodatabox
slug: aerodatabox-domain-security
source_filename: aerodatabox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aerodatabox.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:37:40 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: doc.aerodatabox.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:37:40 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: prod.api.market\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:46:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aerodatabox.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n- domain: api.market\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aerodatabox/security/aerodatabox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Aviation
- Flights
- Aerospace
- Flight Data
- Airport Data
---
