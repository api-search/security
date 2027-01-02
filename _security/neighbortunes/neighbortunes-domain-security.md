---
api_specs:
- filename: neighbortunes-albums-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Albums.{format} API
  slug: neighbortunes-albums-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-albums-format-api-openapi.yml
- filename: neighbortunes-appearances-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Appearances.{format} API
  slug: neighbortunes-appearances-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-appearances-format-api-openapi.yml
- filename: neighbortunes-jamcharts-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Jamcharts.{format} API
  slug: neighbortunes-jamcharts-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-jamcharts-format-api-openapi.yml
- filename: neighbortunes-latest-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Latest.{format} API
  slug: neighbortunes-latest-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-latest-format-api-openapi.yml
- filename: neighbortunes-links-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Links.{format} API
  slug: neighbortunes-links-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-links-format-api-openapi.yml
- filename: neighbortunes-list-api-openapi.yml
  format: yaml
  label: Neighbortunes List API
  slug: neighbortunes-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-list-api-openapi.yml
- filename: neighbortunes-metadata-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Metadata.{format} API
  slug: neighbortunes-metadata-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-metadata-format-api-openapi.yml
- filename: neighbortunes-setlists-api-openapi.yml
  format: yaml
  label: Neighbortunes Setlists API
  slug: neighbortunes-setlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-setlists-api-openapi.yml
- filename: neighbortunes-setlists-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Setlists.{format} API
  slug: neighbortunes-setlists-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-setlists-format-api-openapi.yml
- filename: neighbortunes-shows-api-openapi.yml
  format: yaml
  label: Neighbortunes Shows API
  slug: neighbortunes-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-shows-api-openapi.yml
- filename: neighbortunes-shows-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Shows.{format} API
  slug: neighbortunes-shows-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-shows-format-api-openapi.yml
- filename: neighbortunes-songs-api-openapi.yml
  format: yaml
  label: Neighbortunes Songs API
  slug: neighbortunes-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-songs-api-openapi.yml
- filename: neighbortunes-songs-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Songs.{format} API
  slug: neighbortunes-songs-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-songs-format-api-openapi.yml
- filename: neighbortunes-uploads-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Uploads.{format} API
  slug: neighbortunes-uploads-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-uploads-format-api-openapi.yml
- filename: neighbortunes-venues-api-openapi.yml
  format: yaml
  label: Neighbortunes Venues API
  slug: neighbortunes-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-venues-api-openapi.yml
- filename: neighbortunes-venues-format-api-openapi.yml
  format: yaml
  label: Neighbortunes Venues.{format} API
  slug: neighbortunes-venues-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neighbortunes/openapi/neighbortunes-venues-format-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neighbortunes.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 13:18:59 2027 GMT
  host: neighbortunes.net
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
- cert_expires: Feb 25 13:18:59 2027 GMT
  host: www.neighbortunes.net
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Neighbortunes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neighbortunes, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Neighbortunes
provider_slug: neighbortunes
slug: neighbortunes-domain-security
source_filename: neighbortunes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neighbortunes.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:18:59 2027 GMT\n  hsts: false\n- host: www.neighbortunes.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:18:59 2027 GMT\n  hsts: null\ndomains:\n- domain: neighbortunes.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neighbortunes/security/neighbortunes-domain-security.yml
summary_line: TLSv1.3
tags:
- Music
- Setlists
- Fan Site
---
