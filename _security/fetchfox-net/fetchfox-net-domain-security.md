---
api_specs:
- filename: fetchfox-net-account-api-openapi.yml
  format: yaml
  label: fetchfox-net Account API
  slug: fetchfox-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-account-api-openapi.yml
- filename: fetchfox-net-bulk-api-openapi.yml
  format: yaml
  label: fetchfox-net Bulk API
  slug: fetchfox-net-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-bulk-api-openapi.yml
- filename: fetchfox-net-facebook-api-openapi.yml
  format: yaml
  label: fetchfox-net Facebook API
  slug: fetchfox-net-facebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-facebook-api-openapi.yml
- filename: fetchfox-net-instagram-api-openapi.yml
  format: yaml
  label: fetchfox-net Instagram API
  slug: fetchfox-net-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-instagram-api-openapi.yml
- filename: fetchfox-net-status-api-openapi.yml
  format: yaml
  label: fetchfox-net Status API
  slug: fetchfox-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-status-api-openapi.yml
- filename: fetchfox-net-tiktok-api-openapi.yml
  format: yaml
  label: fetchfox-net Tiktok API
  slug: fetchfox-net-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-tiktok-api-openapi.yml
- filename: fetchfox-net-youtube-api-openapi.yml
  format: yaml
  label: fetchfox-net YouTube API
  slug: fetchfox-net-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-youtube-api-openapi.yml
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
  domain: fetchfox.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 12:42:18 2027 GMT
  host: fetchfox.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 16:12:18 2027 GMT
  host: api.fetchfox.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: fetchfox-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fetchfox-net, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: fetchfox-net
provider_slug: fetchfox-net
slug: fetchfox-net-domain-security
source_filename: fetchfox-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fetchfox.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:42:18 2027 GMT\n  hsts: false\n- host: api.fetchfox.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 16:12:18 2027 GMT\n  hsts: null\ndomains:\n- domain: fetchfox.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fetchfox-net/security/fetchfox-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Data
- Media
- YouTube
- Instagram
- TikTok
---
