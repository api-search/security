---
api_specs:
- filename: geocode-farm-openapi-generated.yml
  format: yaml
  label: Geocode.Farm API
  slug: geocode-farm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocode-farm/openapi/_ae-authored/geocode-farm-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geocodefarm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 08:58:30 2027 GMT
  host: geocodefarm.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 16:31:58 2027 GMT
  host: api.geocodefarm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Geocode.Farm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geocode.Farm, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Geocode.Farm
provider_slug: geocode-farm
slug: geocode-farm-domain-security
source_filename: geocode-farm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geocodefarm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:58:30 2027 GMT\n  hsts: false\n- host: api.geocodefarm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:31:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geocodefarm.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geocode-farm/security/geocode-farm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Geocoding
- Location
- Data
- Services
---
