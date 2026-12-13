---
api_specs:
- filename: spire-maritime.postman_collection.json
  format: json
  label: Spire Maritime Vessels API
  slug: spire-maritime-vessels-api
  spec_type: Postman
  url: https://artifacts.apis.io/spire-maritime/collections/spire-maritime.postman_collection.json
- filename: spire-maritime-openapi-generated.yml
  format: yaml
  label: Spire Maritime API
  slug: spire-maritime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spire-maritime/openapi/_ae-authored/spire-maritime-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: spire.com
  spf: true
hosts:
- cert_expires: Mar 10 01:38:46 2027 GMT
  host: spire.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  9 11:33:43 2027 GMT
  host: documentation.spire.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- host: api.spire.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1147)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spire Maritime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spire Maritime, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spire Maritime
provider_slug: spire-maritime
slug: spire-maritime-domain-security
source_filename: spire-maritime-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spire.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:38:46 2027 GMT\n  hsts: false\n- host: documentation.spire.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:33:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spire.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    (_ssl.c:1147)'\n  hsts: null\ndomains:\n- domain: spire.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spire-maritime/security/spire-maritime-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vessel Tracking
- AIS
- Maritime
- Satellite AIS
- Ship Tracking
- Real-Time Data
- Maritime Data
- Predicted ETA
- Port Events
- Location
- GraphQL
---
