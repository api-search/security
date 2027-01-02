---
api_specs:
- filename: university-of-maryland-college-park-art-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Art API
  slug: university-of-maryland-college-park-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-art-api-openapi.yml
- filename: university-of-maryland-college-park-makerspace-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Makerspace API
  slug: university-of-maryland-college-park-makerspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-makerspace-api-openapi.yml
- filename: university-of-maryland-college-park-mckeldin-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Mckeldin API
  slug: university-of-maryland-college-park-mckeldin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-mckeldin-api-openapi.yml
- filename: university-of-maryland-college-park-mspal-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Mspal API
  slug: university-of-maryland-college-park-mspal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-mspal-api-openapi.yml
- filename: university-of-maryland-college-park-stem-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Stem API
  slug: university-of-maryland-college-park-stem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-stem-api-openapi.yml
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
  domain: umd.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
hosts:
- cert_expires: Jan 27 07:35:13 2027 GMT
  host: www.umd.edu
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: opendata.lib.umd.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 23:59:59 2027 GMT
  host: api.fcrepo.lib.umd.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Maryland College Park Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Maryland College Park, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Maryland College Park
provider_slug: university-of-maryland-college-park
slug: university-of-maryland-college-park-domain-security
source_filename: university-of-maryland-college-park-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.umd.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:35:13 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: opendata.lib.umd.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fcrepo.lib.umd.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: umd.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-maryland-college-park/security/university-of-maryland-college-park-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United States
- Maryland
- Public Research University
- Land Grant
- Big Ten
- Library
- Research Data
- Digital Collections
- Identity Federation
- OAI-PMH
- Open Data
- Geospatial
---
