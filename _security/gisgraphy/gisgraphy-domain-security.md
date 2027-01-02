---
api_specs:
- filename: gisgraphy-openapi-generated.yml
  format: yaml
  label: Gisgraphy API
  slug: gisgraphy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisgraphy/openapi/_ae-authored/gisgraphy-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gisgraphy.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 13:45:34 2027 GMT
  host: gisgraphy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 12 17:28:33 2027 GMT
  host: www.gisgraphy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: services.gisgraphy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gisgraphy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gisgraphy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gisgraphy
provider_slug: gisgraphy
slug: gisgraphy-domain-security
source_filename: gisgraphy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gisgraphy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 12 13:45:34 2027 GMT\n  hsts: false\n- host: www.gisgraphy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 12 17:28:33 2027 GMT\n  hsts: false\n- host: services.gisgraphy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: gisgraphy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gisgraphy/security/gisgraphy-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Geocoding
- Geolocation
- Open Source
- Maps
---
