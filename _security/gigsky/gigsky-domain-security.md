---
api_specs:
- filename: gigsky-openapi.yml
  format: yaml
  label: GigSky Plans & Catalog API
  slug: gigsky-plans-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gigsky/openapi/_original/gigsky-openapi.yml
- filename: gigsky-openapi.yml
  format: yaml
  label: GigSky eSIM Provisioning API
  slug: gigsky-esim-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gigsky/openapi/_original/gigsky-openapi.yml
- filename: gigsky-openapi.yml
  format: yaml
  label: GigSky Orders API
  slug: gigsky-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gigsky/openapi/_original/gigsky-openapi.yml
- filename: gigsky-openapi.yml
  format: yaml
  label: GigSky Usage API
  slug: gigsky-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gigsky/openapi/_original/gigsky-openapi.yml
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
  domain: gigsky.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 18 10:58:14 2027 GMT
  host: www.gigsky.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.gigsky.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GigSky Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GigSky, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GigSky
provider_slug: gigsky
slug: gigsky-domain-security
source_filename: gigsky-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gigsky.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 10:58:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gigsky.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gigsky.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gigsky/security/gigsky-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- eSIM
- Mobile Data
- Roaming
- Connectivity
- IoT
- Telecommunications
---
