---
api_specs:
- filename: warner-music-group-artists-api-openapi.yml
  format: yaml
  label: Warner Music Group Artists API
  slug: warner-music-group-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-music-group/openapi/warner-music-group-artists-api-openapi.yml
- filename: warner-music-group-catalog-api-openapi.yml
  format: yaml
  label: Warner Music Group Catalog API
  slug: warner-music-group-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-music-group/openapi/warner-music-group-catalog-api-openapi.yml
- filename: warner-music-group-licenses-api-openapi.yml
  format: yaml
  label: Warner Music Group Licenses API
  slug: warner-music-group-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-music-group/openapi/warner-music-group-licenses-api-openapi.yml
- filename: warner-music-group-tracks-api-openapi.yml
  format: yaml
  label: Warner Music Group Tracks API
  slug: warner-music-group-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-music-group/openapi/warner-music-group-tracks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wmg.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wmgmusiclicensing.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 20:33:30 2027 GMT
  host: www.wmg.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 00:21:17 2027 GMT
  host: www.wmgmusiclicensing.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 17:15:10 2027 GMT
  host: warnerchappell.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Warner Music Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Warner Music Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Warner Music Group
provider_slug: warner-music-group
slug: warner-music-group-domain-security
source_filename: warner-music-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wmg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:33:30 2027 GMT\n  hsts: false\n- host: www.wmgmusiclicensing.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:21:17 2027 GMT\n  hsts: null\n- host: warnerchappell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:15:10 2027 GMT\n  hsts: false\ndomains:\n- domain: wmg.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: wmgmusiclicensing.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warner-music-group/security/warner-music-group-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Music
- Entertainment
- Streaming
- Licensing
- Publishing
---
