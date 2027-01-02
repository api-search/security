---
api_specs:
- filename: podcaststotext-com-episodes-api-openapi.yml
  format: yaml
  label: Podcast to Text Episodes API
  slug: podcaststotext-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-episodes-api-openapi.yml
- filename: podcaststotext-com-podcasts-api-openapi.yml
  format: yaml
  label: Podcast to Text Podcasts API
  slug: podcaststotext-com-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-podcasts-api-openapi.yml
- filename: podcaststotext-com-shows-api-openapi.yml
  format: yaml
  label: Podcast to Text Shows API
  slug: podcaststotext-com-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-shows-api-openapi.yml
- filename: podcaststotext-com-transcriptions-api-openapi.yml
  format: yaml
  label: Podcast to Text Transcriptions API
  slug: podcaststotext-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-transcriptions-api-openapi.yml
- filename: podcaststotext-com-uploads-api-openapi.yml
  format: yaml
  label: Podcast to Text Uploads API
  slug: podcaststotext-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-uploads-api-openapi.yml
- filename: podcaststotext-com-usage-api-openapi.yml
  format: yaml
  label: Podcast to Text Usage API
  slug: podcaststotext-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-usage-api-openapi.yml
- filename: podcaststotext-com-webhooks-api-openapi.yml
  format: yaml
  label: Podcast to Text Webhooks API
  slug: podcaststotext-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-webhooks-api-openapi.yml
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
  domain: podcaststotext.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 09:22:31 2027 GMT
  host: podcaststotext.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Podcast to Text Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Podcast to Text, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Podcast to Text
provider_slug: podcaststotext-com
slug: podcaststotext-com-domain-security
source_filename: podcaststotext-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: podcaststotext.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:22:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: podcaststotext.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/podcaststotext-com/security/podcaststotext-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Podcasts
- Transcription
- Artificial Intelligence
- Audio
---
