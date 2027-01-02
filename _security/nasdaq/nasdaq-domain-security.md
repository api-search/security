---
api_specs:
- filename: nasdaq-asyncapi.yml
  format: yaml
  label: Nasdaq Cloud Data Service (NCDS) — Kafka Streams
  slug: nasdaq-cloud-data-service-ncds-kafka-streams
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/nasdaq/refs/heads/main/asyncapi/nasdaq-asyncapi.yml
- filename: nasdaq-ncds-rest-postman-collection.json
  format: json
  label: Nasdaq Cloud Data Service (NCDS) REST API
  slug: nasdaq-cloud-data-service-ncds-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/nasdaq/postman/nasdaq-ncds-rest-postman-collection.json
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
  domain: nasdaq.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - globalsign
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: www.nasdaq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: streams.ncds.nasdaq.com
  https: false
  https_record:
    present: false
- cert_expires: Feb  9 04:44:16 2027 GMT
  host: data.nasdaq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nasdaq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nasdaq, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nasdaq
provider_slug: nasdaq
slug: nasdaq-domain-security
source_filename: nasdaq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nasdaq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: null\n- host: streams.ncds.nasdaq.com\n  https_record:\n    present: false\n  https: false\n- host: data.nasdaq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:44:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nasdaq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/nasdaq/security/nasdaq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Marketplace
- Financial Data
- Fortune 1000
- Kafka
- Market Data
- Stock Exchange
- Streaming
- Financial Services
- Capital Markets
- Economics
---
