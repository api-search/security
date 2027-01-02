---
api_specs:
- filename: tribune-media-celebrities-api-openapi.yml
  format: yaml
  label: Tribune Media Celebrities API
  slug: tribune-media-celebrities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-celebrities-api-openapi.yml
- filename: tribune-media-lineups-api-openapi.yml
  format: yaml
  label: Tribune Media Lineups API
  slug: tribune-media-lineups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-lineups-api-openapi.yml
- filename: tribune-media-movies-api-openapi.yml
  format: yaml
  label: Tribune Media Movies API
  slug: tribune-media-movies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-movies-api-openapi.yml
- filename: tribune-media-online-video-api-openapi.yml
  format: yaml
  label: Tribune Media Online Video API
  slug: tribune-media-online-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-online-video-api-openapi.yml
- filename: tribune-media-programs-api-openapi.yml
  format: yaml
  label: Tribune Media Programs API
  slug: tribune-media-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-programs-api-openapi.yml
- filename: tribune-media-series-api-openapi.yml
  format: yaml
  label: Tribune Media Series API
  slug: tribune-media-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-series-api-openapi.yml
- filename: tribune-media-social-api-openapi.yml
  format: yaml
  label: Tribune Media Social API
  slug: tribune-media-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-social-api-openapi.yml
- filename: tribune-media-sports-api-openapi.yml
  format: yaml
  label: Tribune Media Sports API
  slug: tribune-media-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-sports-api-openapi.yml
- filename: tribune-media-stations-api-openapi.yml
  format: yaml
  label: Tribune Media Stations API
  slug: tribune-media-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-stations-api-openapi.yml
- filename: tribune-media-theatres-api-openapi.yml
  format: yaml
  label: Tribune Media Theatres API
  slug: tribune-media-theatres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribune-media/openapi/tribune-media-theatres-api-openapi.yml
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
  domain: tribunemedia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issuewild "globalsign.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tmsapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 05:23:34 2027 GMT
  host: www.tribunemedia.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 09:21:17 2027 GMT
  host: data.tmsapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tribune Media Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tribune Media, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tribune Media
provider_slug: tribune-media
slug: tribune-media-domain-security
source_filename: tribune-media-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tribunemedia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:23:34 2027 GMT\n  hsts: false\n- host: data.tmsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 09:21:17 2027 GMT\n  hsts: null\ndomains:\n- domain: tribunemedia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tmsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"globalsign.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tribune-media/security/tribune-media-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Media
- Entertainment
- Broadcasting
- Television
- Movies
- Sports
- Celebrity
- Fortune 1000
---
