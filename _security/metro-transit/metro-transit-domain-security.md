---
api_specs:
- filename: metro-transit-alerts-api-openapi.yml
  format: yaml
  label: Metro Transit Alerts API
  slug: metro-transit-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metro-transit/openapi/metro-transit-alerts-api-openapi.yml
- filename: metro-transit-nextrip-api-openapi.yml
  format: yaml
  label: Metro Transit NexTrip API
  slug: metro-transit-nextrip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metro-transit/openapi/metro-transit-nextrip-api-openapi.yml
- filename: metro-transit-planner-api-openapi.yml
  format: yaml
  label: Metro Transit Planner API
  slug: metro-transit-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metro-transit/openapi/metro-transit-planner-api-openapi.yml
- filename: metro-transit-schedule-api-openapi.yml
  format: yaml
  label: Metro Transit Schedule API
  slug: metro-transit-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metro-transit/openapi/metro-transit-schedule-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: metrotransit.org
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 27 07:16:56 2027 GMT
  host: www.metrotransit.org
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
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: svc.metrotransit.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Metro Transit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metro Transit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Metro Transit
provider_slug: metro-transit
slug: metro-transit-domain-security
source_filename: metro-transit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metrotransit.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:16:56 2027 GMT\n  hsts: false\n- host: svc.metrotransit.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: metrotransit.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metro-transit/security/metro-transit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Minneapolis
- Minnesota
- Public Transportation
- Real-Time
- Transit
---
