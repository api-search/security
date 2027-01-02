---
api_specs:
- filename: audiodelivery-net-api-keys-api-openapi.yml
  format: yaml
  label: Audio Delivery Network API Keys API
  slug: audiodelivery-net-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-api-keys-api-openapi.yml
- filename: audiodelivery-net-collections-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Collections API
  slug: audiodelivery-net-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-collections-api-openapi.yml
- filename: audiodelivery-net-cover-images-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Cover Images API
  slug: audiodelivery-net-cover-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-cover-images-api-openapi.yml
- filename: audiodelivery-net-creators-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Creators API
  slug: audiodelivery-net-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-creators-api-openapi.yml
- filename: audiodelivery-net-organizations-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Organizations API
  slug: audiodelivery-net-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-organizations-api-openapi.yml
- filename: audiodelivery-net-play-sessions-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Play Sessions API
  slug: audiodelivery-net-play-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-play-sessions-api-openapi.yml
- filename: audiodelivery-net-tracks-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Tracks API
  slug: audiodelivery-net-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-tracks-api-openapi.yml
- filename: audiodelivery-net-upload-sessions-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Upload Sessions API
  slug: audiodelivery-net-upload-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-upload-sessions-api-openapi.yml
- filename: audiodelivery-net-variants-api-openapi.yml
  format: yaml
  label: Audio Delivery Network Variants API
  slug: audiodelivery-net-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiodelivery-net/openapi/audiodelivery-net-variants-api-openapi.yml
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
  domain: audiodeliverynetwork.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audiodelivery.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 06:36:58 2027 GMT
  host: audiodeliverynetwork.com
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
- cert_expires: Feb 15 05:48:45 2027 GMT
  host: api.audiodelivery.net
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Audio Delivery Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Audio Delivery Network, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Audio Delivery Network
provider_slug: audiodelivery-net
slug: audiodelivery-net-domain-security
source_filename: audiodelivery-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audiodeliverynetwork.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:36:58 2027 GMT\n  hsts: false\n- host: api.audiodelivery.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:48:45 2027 GMT\n  hsts: false\ndomains:\n- domain: audiodeliverynetwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: audiodelivery.net\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audiodelivery-net/security/audiodelivery-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Audio
- Streaming
- CDN
- Web Components
---
