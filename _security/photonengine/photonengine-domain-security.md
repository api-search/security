---
api_specs:
- filename: photonengine-asyncapi.yml
  format: yaml
  label: Photon Realtime Transport Protocol
  slug: photonengine-realtime-transport-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/photonengine/asyncapi/photonengine-asyncapi.yml
- filename: photonengine-custom-authentication-api-openapi.yml
  format: yaml
  label: Photon Engine Custom Authentication API
  slug: photonengine-custom-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photonengine/openapi/photonengine-custom-authentication-api-openapi.yml
- filename: photonengine-room-lifecycle-webhooks-api-openapi.yml
  format: yaml
  label: Photon Engine Room Lifecycle WebHooks API
  slug: photonengine-room-lifecycle-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photonengine/openapi/photonengine-room-lifecycle-webhooks-api-openapi.yml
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
  domain: photonengine.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - stripe
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:admin@exitgames.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exitgames.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Feb 15 07:19:50 2027 GMT
  host: www.photonengine.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 07:19:50 2027 GMT
  host: doc.photonengine.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: ns.exitgames.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Photon Engine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Photon Engine, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Photon Engine
provider_slug: photonengine
slug: photonengine-domain-security
source_filename: photonengine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.photonengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:19:50 2027 GMT\n  hsts: false\n- host: doc.photonengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:19:50 2027 GMT\n  hsts: false\n- host: ns.exitgames.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: photonengine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: exitgames.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:admin@exitgames.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/photonengine/security/photonengine-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Gaming
- Multiplayer
- Real-Time
- Netcode
- Game Networking
- WebSocket
- Binary Protocol
---
