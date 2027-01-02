---
api_specs:
- filename: spacetrack-ancillary-api-openapi.yml
  format: yaml
  label: Space-Track Ancillary API
  slug: spacetrack-ancillary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacetrack/openapi/spacetrack-ancillary-api-openapi.yml
- filename: spacetrack-authentication-api-openapi.yml
  format: yaml
  label: Space-Track Authentication API
  slug: spacetrack-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacetrack/openapi/spacetrack-authentication-api-openapi.yml
- filename: spacetrack-conjunction-data-api-openapi.yml
  format: yaml
  label: Space-Track Conjunction Data API
  slug: spacetrack-conjunction-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacetrack/openapi/spacetrack-conjunction-data-api-openapi.yml
- filename: spacetrack-decay-predictions-api-openapi.yml
  format: yaml
  label: Space-Track Decay Predictions API
  slug: spacetrack-decay-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacetrack/openapi/spacetrack-decay-predictions-api-openapi.yml
- filename: spacetrack-general-perturbations-api-openapi.yml
  format: yaml
  label: Space-Track General Perturbations API
  slug: spacetrack-general-perturbations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacetrack/openapi/spacetrack-general-perturbations-api-openapi.yml
- filename: spacetrack-satellite-catalog-api-openapi.yml
  format: yaml
  label: Space-Track Satellite Catalog API
  slug: spacetrack-satellite-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacetrack/openapi/spacetrack-satellite-catalog-api-openapi.yml
- filename: spacetrack-tracking-and-impact-prediction-api-openapi.yml
  format: yaml
  label: Space-Track Tracking and Impact Prediction API
  slug: spacetrack-tracking-and-impact-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacetrack/openapi/spacetrack-tracking-and-impact-prediction-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: space-track.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: space-track.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''space-track'
- cert_expires: Feb  8 10:44:19 2027 GMT
  host: www.space-track.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Space-Track Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Space-Track, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Space-Track
provider_slug: spacetrack
slug: spacetrack-domain-security
source_filename: spacetrack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: space-track.org\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''space-track'\n  hsts: null\n- host: www.space-track.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:44:19 2027 GMT\n  hsts: false\ndomains:\n- domain: space-track.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spacetrack/security/spacetrack-domain-security.yml
summary_line: TLSv1.3
tags:
- Space
- Satellite
- TLE
- Orbital Data
- Space Surveillance
- Debris Tracking
- Conjunction Data
- US Military
---
