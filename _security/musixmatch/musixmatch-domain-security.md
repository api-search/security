---
api_specs:
- filename: musixmatch-album-api-openapi.yml
  format: yaml
  label: Musixmatch Album API
  slug: musixmatch-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-album-api-openapi.yml
- filename: musixmatch-artist-api-openapi.yml
  format: yaml
  label: Musixmatch Artist API
  slug: musixmatch-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-artist-api-openapi.yml
- filename: musixmatch-lyrics-api-openapi.yml
  format: yaml
  label: Musixmatch Lyrics API
  slug: musixmatch-lyrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-lyrics-api-openapi.yml
- filename: musixmatch-snippets-api-openapi.yml
  format: yaml
  label: Musixmatch Snippets API
  slug: musixmatch-snippets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-snippets-api-openapi.yml
- filename: musixmatch-subtitle-api-openapi.yml
  format: yaml
  label: Musixmatch Subtitle API
  slug: musixmatch-subtitle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-subtitle-api-openapi.yml
- filename: musixmatch-track-api-openapi.yml
  format: yaml
  label: Musixmatch Track API
  slug: musixmatch-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-track-api-openapi.yml
- filename: musixmatch-charts-api-openapi.yml
  format: yaml
  label: Musixmatch Charts API
  slug: musixmatch-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-charts-api-openapi.yml
- filename: musixmatch-enterprise-api-openapi.yml
  format: yaml
  label: Musixmatch Enterprise API
  slug: musixmatch-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-enterprise-api-openapi.yml
- filename: musixmatch-matcher-api-openapi.yml
  format: yaml
  label: Musixmatch Matcher API
  slug: musixmatch-matcher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-matcher-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: musixmatch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
  - postman
hosts:
- cert_expires: Apr 29 15:08:28 2027 GMT
  host: www.musixmatch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  5 20:46:48 2027 GMT
  host: developer.musixmatch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 15:08:28 2027 GMT
  host: api.musixmatch.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Musixmatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Musixmatch, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Musixmatch
provider_slug: musixmatch
slug: musixmatch-domain-security
source_filename: musixmatch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.musixmatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 29 15:08:28 2027 GMT\n  hsts: false\n- host: developer.musixmatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:46:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.musixmatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 29 15:08:28 2027 GMT\n  hsts: null\ndomains:\n- domain: musixmatch.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  -\
  \ google\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/musixmatch/security/musixmatch-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Lyrics
- Music
- Translation
- Data
- Royalties
- Catalog
- Music Tech
---
