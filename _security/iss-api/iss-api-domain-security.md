---
api_specs:
- filename: iss-api-astronauts-api-openapi.yml
  format: yaml
  label: ISS Location API (Open Notify) Astronauts API
  slug: iss-api-astronauts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iss-api/openapi/iss-api-astronauts-api-openapi.yml
- filename: iss-api-iss-location-api-openapi.yml
  format: yaml
  label: ISS Location API (Open Notify) ISS Location API
  slug: iss-api-iss-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iss-api/openapi/iss-api-iss-location-api-openapi.yml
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
  domain: open-notify.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: open-notify.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''open-notify'
- host: api.open-notify.org
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ISS Location API (Open Notify) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ISS Location API (Open Notify), probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ISS Location API (Open Notify)
provider_slug: iss-api
slug: iss-api-domain-security
source_filename: iss-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: open-notify.org\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''open-notify'\n  hsts: null\n- host: api.open-notify.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: open-notify.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iss-api/security/iss-api-domain-security.yml
summary_line: DMARC
tags:
- Space
- ISS
- International Space Station
- NASA
- Location
- Geolocation
- Astronauts
- Real-Time
- Open Source
- Public APIs
- Free
---
