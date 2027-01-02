---
api_specs:
- filename: lightstream-backendauthenticationservice-api-openapi.yml
  format: yaml
  label: Lightstream BackendAuthenticationService API
  slug: lightstream-backendauthenticationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-backendauthenticationservice-api-openapi.yml
- filename: lightstream-collectionservice-api-openapi.yml
  format: yaml
  label: Lightstream CollectionService API
  slug: lightstream-collectionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-collectionservice-api-openapi.yml
- filename: lightstream-destinationservice-api-openapi.yml
  format: yaml
  label: Lightstream DestinationService API
  slug: lightstream-destinationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-destinationservice-api-openapi.yml
- filename: lightstream-layerservice-api-openapi.yml
  format: yaml
  label: Lightstream LayerService API
  slug: lightstream-layerservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-layerservice-api-openapi.yml
- filename: lightstream-layoutservice-api-openapi.yml
  format: yaml
  label: Lightstream LayoutService API
  slug: lightstream-layoutservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-layoutservice-api-openapi.yml
- filename: lightstream-projectservice-api-openapi.yml
  format: yaml
  label: Lightstream ProjectService API
  slug: lightstream-projectservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-projectservice-api-openapi.yml
- filename: lightstream-publicauthenticationservice-api-openapi.yml
  format: yaml
  label: Lightstream PublicAuthenticationService API
  slug: lightstream-publicauthenticationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-publicauthenticationservice-api-openapi.yml
- filename: lightstream-sourceservice-api-openapi.yml
  format: yaml
  label: Lightstream SourceService API
  slug: lightstream-sourceservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-sourceservice-api-openapi.yml
- filename: lightstream-authentication-service-api-openapi.yml
  format: yaml
  label: Lightstream Authentication Service API
  slug: lightstream-authentication-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-authentication-service-api-openapi.yml
- filename: lightstream-event-service-api-openapi.yml
  format: yaml
  label: Lightstream Event Service API
  slug: lightstream-event-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightstream/openapi/lightstream-event-service-api-openapi.yml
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
  domain: golightstream.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: api.stream
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 14:20:53 2027 GMT
  host: golightstream.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 21:24:13 2027 GMT
  host: www.api.stream
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 21:24:13 2027 GMT
  host: live.api.stream
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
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
name: Lightstream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightstream, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lightstream
provider_slug: lightstream
slug: lightstream-domain-security
source_filename: lightstream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: golightstream.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:20:53 2027 GMT\n  hsts: false\n- host: www.api.stream\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:24:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: live.api.stream\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:24:13 2027 GMT\n  hsts: null\ndomains:\n- domain: golightstream.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: api.stream\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightstream/security/lightstream-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video
- Live Streaming
- Broadcasting
- WebRTC
- RTMP
- Media
- Compositing
- Real-Time
- Event
- gRPC
- Creator Tools
---
