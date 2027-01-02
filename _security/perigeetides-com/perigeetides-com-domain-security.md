---
api_specs:
- filename: perigeetides-com-astronomy-api-openapi.yml
  format: yaml
  label: Perigee Tides Astronomy API
  slug: perigeetides-com-astronomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-astronomy-api-openapi.yml
- filename: perigeetides-com-coast-api-openapi.yml
  format: yaml
  label: Perigee Tides Coast API
  slug: perigeetides-com-coast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-coast-api-openapi.yml
- filename: perigeetides-com-decisions-api-openapi.yml
  format: yaml
  label: Perigee Tides Decisions API
  slug: perigeetides-com-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-decisions-api-openapi.yml
- filename: perigeetides-com-observations-api-openapi.yml
  format: yaml
  label: Perigee Tides Observations API
  slug: perigeetides-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-observations-api-openapi.yml
- filename: perigeetides-com-platform-api-openapi.yml
  format: yaml
  label: Perigee Tides Platform API
  slug: perigeetides-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-platform-api-openapi.yml
- filename: perigeetides-com-stations-api-openapi.yml
  format: yaml
  label: Perigee Tides Stations API
  slug: perigeetides-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-stations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: perigeetides.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 16:30:20 2027 GMT
  host: perigeetides.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Perigee Tides Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perigee Tides, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Perigee Tides
provider_slug: perigeetides-com
slug: perigeetides-com-domain-security
source_filename: perigeetides-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perigeetides.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:30:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: perigeetides.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perigeetides-com/security/perigeetides-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Tides
- NOAA
- Marine Weather
---
