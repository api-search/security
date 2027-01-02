---
api_specs:
- filename: podcast-co-episodes-api-openapi.yml
  format: yaml
  label: Podcast.co Episodes API
  slug: podcast-co-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcast-co/openapi/podcast-co-episodes-api-openapi.yml
- filename: podcast-co-podcast-page-api-openapi.yml
  format: yaml
  label: Podcast.co podcast page API
  slug: podcast-co-podcast-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcast-co/openapi/podcast-co-podcast-page-api-openapi.yml
- filename: podcast-co-podcasts-api-openapi.yml
  format: yaml
  label: Podcast.co Podcasts API
  slug: podcast-co-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcast-co/openapi/podcast-co-podcasts-api-openapi.yml
- filename: podcast-co-subscribe-button-api-openapi.yml
  format: yaml
  label: Podcast.co subscribe button API
  slug: podcast-co-subscribe-button-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcast-co/openapi/podcast-co-subscribe-button-api-openapi.yml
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
  domain: podcast.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pod.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 11:07:38 2027 GMT
  host: podcast.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 18 21:47:04 2027 GMT
  host: developers-36dc921ce4.podcast.co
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
- cert_expires: Feb 13 07:43:57 2027 GMT
  host: public-api.pod.co
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Podcast.co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Podcast.co, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Podcast.co
provider_slug: podcast-co
slug: podcast-co-domain-security
source_filename: podcast-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: podcast.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:07:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers-36dc921ce4.podcast.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 21:47:04 2027 GMT\n  hsts: false\n- host: public-api.pod.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:43:57 2027 GMT\n  hsts: null\ndomains:\n- domain: podcast.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pod.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/podcast-co/security/podcast-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Podcasts
- Hosting
- Audio
- Software-as-a-Service
- Media
---
