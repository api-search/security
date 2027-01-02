---
api_specs:
- filename: mobilitydata-config-api-openapi.yml
  format: yaml
  label: MobilityData Config API
  slug: mobilitydata-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-config-api-openapi.yml
- filename: mobilitydata-early-access-api-openapi.yml
  format: yaml
  label: MobilityData Early Access API
  slug: mobilitydata-early-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-early-access-api-openapi.yml
- filename: mobilitydata-licenses-api-openapi.yml
  format: yaml
  label: MobilityData Licenses API
  slug: mobilitydata-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-licenses-api-openapi.yml
- filename: mobilitydata-notifications-api-openapi.yml
  format: yaml
  label: MobilityData Notifications API
  slug: mobilitydata-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-notifications-api-openapi.yml
- filename: mobilitydata-operations-api-openapi.yml
  format: yaml
  label: MobilityData Operations API
  slug: mobilitydata-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-operations-api-openapi.yml
- filename: mobilitydata-parquet-api-openapi.yml
  format: yaml
  label: MobilityData Parquet API
  slug: mobilitydata-parquet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-parquet-api-openapi.yml
- filename: mobilitydata-users-api-openapi.yml
  format: yaml
  label: MobilityData Users API
  slug: mobilitydata-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilitydata/openapi/mobilitydata-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:it@mobilitydata.org"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: mobilitydata.org
    published: true
  dnssec: true
  dnssec_validated: true
  domain: mobilitydata.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
  - twilio
hosts:
- cert_expires: Mar  8 10:33:16 2027 GMT
  host: mobilitydata.org
  hsts: true
  hsts_max_age: 31536000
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
- host: api.mobilitydata.org
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MobilityData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MobilityData, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MobilityData
provider_slug: mobilitydata
slug: mobilitydata-domain-security
source_filename: mobilitydata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mobilitydata.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:33:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mobilitydata.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mobilitydata.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:it@mobilitydata.org\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mobilitydata.org\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mobilitydata/security/mobilitydata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Mobility
- Data Standards
- Open Source
- Non-Profit
- Transportation
---
