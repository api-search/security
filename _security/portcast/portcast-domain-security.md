---
api_specs:
- filename: portcast-augmentation-api-openapi.yml
  format: yaml
  label: Portcast Augmentation API
  slug: portcast-augmentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portcast/openapi/portcast-augmentation-api-openapi.yml
- filename: portcast-container-detail-api-openapi.yml
  format: yaml
  label: Portcast Container Detail API
  slug: portcast-container-detail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portcast/openapi/portcast-container-detail-api-openapi.yml
- filename: portcast-reference-api-openapi.yml
  format: yaml
  label: Portcast Reference API
  slug: portcast-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portcast/openapi/portcast-reference-api-openapi.yml
- filename: portcast-tracking-data-api-openapi.yml
  format: yaml
  label: Portcast Tracking Data API
  slug: portcast-tracking-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portcast/openapi/portcast-tracking-data-api-openapi.yml
- filename: portcast-tracking-upload-api-openapi.yml
  format: yaml
  label: Portcast Tracking Upload API
  slug: portcast-tracking-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portcast/openapi/portcast-tracking-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: portcast.io
  mta_sts: true
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stoplight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 18 09:41:16 2027 GMT
  host: www.portcast.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: portcast.stoplight.io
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
- cert_expires: Jan 18 21:55:43 2027 GMT
  host: api.portcast.io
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
name: Portcast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Portcast, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Portcast
provider_slug: portcast
slug: portcast-domain-security
source_filename: portcast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.portcast.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:41:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portcast.stoplight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: null\n- host: api.portcast.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:55:43 2027 GMT\n  hsts: null\ndomains:\n- domain: portcast.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 6\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stoplight.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/portcast/security/portcast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Supply Chain
- Container Tracking
- Logistics
- Predictive ETA
- Ocean Freight
- Freight
---
