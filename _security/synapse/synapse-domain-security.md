---
api_specs:
- filename: synapse-federation-api-openapi.yml
  format: yaml
  label: Synapse Federation API
  slug: synapse-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-federation-api-openapi.yml
- filename: synapse-media-api-openapi.yml
  format: yaml
  label: Synapse Media API
  slug: synapse-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-media-api-openapi.yml
- filename: synapse-registration-api-openapi.yml
  format: yaml
  label: Synapse Registration API
  slug: synapse-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-registration-api-openapi.yml
- filename: synapse-reports-api-openapi.yml
  format: yaml
  label: Synapse Reports API
  slug: synapse-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-reports-api-openapi.yml
- filename: synapse-rooms-api-openapi.yml
  format: yaml
  label: Synapse Rooms API
  slug: synapse-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-rooms-api-openapi.yml
- filename: synapse-server-api-openapi.yml
  format: yaml
  label: Synapse Server API
  slug: synapse-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-server-api-openapi.yml
- filename: synapse-statistics-api-openapi.yml
  format: yaml
  label: Synapse Statistics API
  slug: synapse-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-statistics-api-openapi.yml
- filename: synapse-users-api-openapi.yml
  format: yaml
  label: Synapse Users API
  slug: synapse-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synapse/openapi/synapse-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:ops@element.io"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: matrix.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 22:11:57 2027 GMT
  host: spec.matrix.org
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Synapse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synapse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Synapse
provider_slug: synapse
slug: synapse-domain-security
source_filename: synapse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spec.matrix.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:11:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: matrix.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:ops@element.io\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synapse/security/synapse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chat
- Collaboration
- Decentralized
- Federation
- Matrix
- Messaging
- Open Source
- Real-Time
---
