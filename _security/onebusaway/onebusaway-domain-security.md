---
api_specs:
- filename: onebusaway-default-api-openapi.yml
  format: yaml
  label: OneBusAway Default API
  slug: onebusaway-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onebusaway/openapi/onebusaway-default-api-openapi.yml
- filename: onebusaway-where-api-openapi.yml
  format: yaml
  label: OneBusAway Where API
  slug: onebusaway-where-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onebusaway/openapi/onebusaway-where-api-openapi.yml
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
  domain: opentransitsoftwarefoundation.org
  mta_sts: false
  mx: 1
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
  domain: onebusaway.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 06:16:52 2027 GMT
  host: opentransitsoftwarefoundation.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 12:04:16 2027 GMT
  host: developer.onebusaway.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 05:56:54 2027 GMT
  host: api.pugetsound.onebusaway.org
  hsts: false
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OneBusAway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OneBusAway, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OneBusAway
provider_slug: onebusaway
slug: onebusaway-domain-security
source_filename: onebusaway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentransitsoftwarefoundation.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:16:52 2027 GMT\n  hsts: false\n- host: developer.onebusaway.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:04:16 2027 GMT\n  hsts: false\n- host: api.pugetsound.onebusaway.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 05:56:54 2027 GMT\n  hsts: false\ndomains:\n- domain: opentransitsoftwarefoundation.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onebusaway.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onebusaway/security/onebusaway-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Transit
- Public Transit
- Real-Time
- Arrivals
- Departures
- Bus
- GTFS
- Open Source
- Stop Data
- Trip Planning
- Service Alerts
- Vehicle Positions
- Open Data
---
