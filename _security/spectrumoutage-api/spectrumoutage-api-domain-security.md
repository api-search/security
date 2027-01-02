---
api_specs:
- filename: spectrumoutage-api-locations-api-openapi.yml
  format: yaml
  label: SpectrumOutage API Locations API
  slug: spectrumoutage-api-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectrumoutage-api/openapi/spectrumoutage-api-locations-api-openapi.yml
- filename: spectrumoutage-api-map-api-openapi.yml
  format: yaml
  label: SpectrumOutage API Map API
  slug: spectrumoutage-api-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectrumoutage-api/openapi/spectrumoutage-api-map-api-openapi.yml
- filename: spectrumoutage-api-reports-api-openapi.yml
  format: yaml
  label: SpectrumOutage API Reports API
  slug: spectrumoutage-api-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectrumoutage-api/openapi/spectrumoutage-api-reports-api-openapi.yml
- filename: spectrumoutage-api-stats-api-openapi.yml
  format: yaml
  label: SpectrumOutage API Stats API
  slug: spectrumoutage-api-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectrumoutage-api/openapi/spectrumoutage-api-stats-api-openapi.yml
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
  domain: spectrumoutage.us
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 10:37:23 2027 GMT
  host: www.spectrumoutage.us
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Feb 10 08:29:58 2027 GMT
  host: api.spectrumoutage.us
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Mar  7 10:37:23 2027 GMT
  host: spectrumoutage.us
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SpectrumOutage API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpectrumOutage API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SpectrumOutage API
provider_slug: spectrumoutage-api
slug: spectrumoutage-api-domain-security
source_filename: spectrumoutage-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spectrumoutage.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  7 10:37:23 2027 GMT\n  hsts: false\n- host: api.spectrumoutage.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 10 08:29:58 2027 GMT\n  hsts: false\n- host: spectrumoutage.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  7 10:37:23 2027 GMT\n  hsts: false\ndomains:\n- domain: spectrumoutage.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spectrumoutage-api/security/spectrumoutage-api-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Spectrum
- Outage
- Internet
- TV
- Phone
- Monitoring
- Status
- ZIP Code
- Telecommunications
- ISP
- Network Status
- Crowdsourced
---
