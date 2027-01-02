---
api_specs:
- filename: captions-audio-api-openapi.yml
  format: yaml
  label: Captions Audio API
  slug: captions-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-audio-api-openapi.yml
- filename: captions-health-api-openapi.yml
  format: yaml
  label: Captions Health API
  slug: captions-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-health-api-openapi.yml
- filename: captions-internal-api-openapi.yml
  format: yaml
  label: Captions Internal API
  slug: captions-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-internal-api-openapi.yml
- filename: captions-meta-text-overlays-api-openapi.yml
  format: yaml
  label: Captions Meta Text Overlays API
  slug: captions-meta-text-overlays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-meta-text-overlays-api-openapi.yml
- filename: captions-root-api-openapi.yml
  format: yaml
  label: Captions Root API
  slug: captions-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-root-api-openapi.yml
- filename: captions-video-captions-api-openapi.yml
  format: yaml
  label: Captions Video Captions API
  slug: captions-video-captions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-video-captions-api-openapi.yml
- filename: captions-videos-api-openapi.yml
  format: yaml
  label: Captions Videos API
  slug: captions-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-videos-api-openapi.yml
- filename: captions-ai-ads-api-openapi.yml
  format: yaml
  label: Captions AI Ads API
  slug: captions-ai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-ai-ads-api-openapi.yml
- filename: captions-ai-creator-api-openapi.yml
  format: yaml
  label: Captions AI Creator API
  slug: captions-ai-creator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-ai-creator-api-openapi.yml
- filename: captions-catalog-api-openapi.yml
  format: yaml
  label: Captions Catalog API
  slug: captions-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-catalog-api-openapi.yml
- filename: captions-internal-fal-api-openapi.yml
  format: yaml
  label: Captions Internal Fal API
  slug: captions-internal-fal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-internal-fal-api-openapi.yml
- filename: captions-videos-v2-api-openapi.yml
  format: yaml
  label: Captions Videos v2 API
  slug: captions-videos-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captions/openapi/captions-videos-v2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mirage.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: captions.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 26 01:06:12 2027 GMT
  host: platform.mirage.app
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 01:03:06 2027 GMT
  host: captions.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 20:41:01 2027 GMT
  host: api.mirage.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Captions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Captions, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Captions
provider_slug: captions
slug: captions-domain-security
source_filename: captions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: platform.mirage.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:06:12 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: captions.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 01:03:06 2027 GMT\n  hsts: false\n- host: api.mirage.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:41:01 2027 GMT\n  hsts: null\ndomains:\n- domain: mirage.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: captions.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/captions/security/captions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Video
- Artificial Intelligence
- Video Editing
- Video Generation
- Captions
- Subtitles
- Text-to-Speech
- AI Avatars
- Content Creation
- Media
- Machine Learning
---
