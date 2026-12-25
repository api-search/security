---
api_specs:
- filename: proxymock-io-jobs-api-openapi.yml
  format: yaml
  label: proxymock Jobs API
  slug: proxymock-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-jobs-api-openapi.yml
- filename: proxymock-io-meta-api-openapi.yml
  format: yaml
  label: proxymock Meta API
  slug: proxymock-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-meta-api-openapi.yml
- filename: proxymock-io-mocks-api-openapi.yml
  format: yaml
  label: proxymock Mocks API
  slug: proxymock-io-mocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-mocks-api-openapi.yml
- filename: proxymock-io-replays-api-openapi.yml
  format: yaml
  label: proxymock Replays API
  slug: proxymock-io-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-replays-api-openapi.yml
- filename: proxymock-io-snapshots-api-openapi.yml
  format: yaml
  label: proxymock Snapshots API
  slug: proxymock-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-snapshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: speedscale.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 17 16:05:50 2027 GMT
  host: speedscale.com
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
name: proxymock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for proxymock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: proxymock
provider_slug: proxymock-io
slug: proxymock-io-domain-security
source_filename: proxymock-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speedscale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 16:05:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: speedscale.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxymock-io/security/proxymock-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- API Mocking
- Traffic Replay
- Service Virtualization
- CLI
- Testing
- CI/CD
---
