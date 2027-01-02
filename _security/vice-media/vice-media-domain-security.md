---
api_specs:
- filename: vice-media-oembed-1-0-api-openapi.yml
  format: yaml
  label: Vice Media Oembed/1.0 API
  slug: vice-media-oembed-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-oembed-1-0-api-openapi.yml
- filename: vice-media-root-api-openapi.yml
  format: yaml
  label: Vice Media Root API
  slug: vice-media-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-root-api-openapi.yml
- filename: vice-media-wp-abilities-v1-api-openapi.yml
  format: yaml
  label: Vice Media Wp Abilities/v1 API
  slug: vice-media-wp-abilities-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-wp-abilities-v1-api-openapi.yml
- filename: vice-media-wp-v2-api-openapi.yml
  format: yaml
  label: Vice Media Wp/v2 API
  slug: vice-media-wp-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-wp-v2-api-openapi.yml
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
  domain: vice.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 12:00:21 2027 GMT
  host: www.vice.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 17 00:15:19 2027 GMT
  host: api.vice.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 20 04:57:35 2027 GMT
  host: video.vice.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vice Media Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vice Media, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vice Media
provider_slug: vice-media
slug: vice-media-domain-security
source_filename: vice-media-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:00:21 2027 GMT\n  hsts: false\n- host: api.vice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 17 00:15:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: video.vice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:57:35 2027 GMT\n  hsts: false\ndomains:\n- domain: vice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vice-media/security/vice-media-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Media
- Publishing
- News
- Digital Media
- Content
- Video
- Entertainment
- WordPress
- Syndication
- oEmbed
- Brooklyn
---
