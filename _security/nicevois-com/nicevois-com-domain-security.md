---
api_specs:
- filename: nicevois-com-account-api-openapi.yml
  format: yaml
  label: NiceVois Account API
  slug: nicevois-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-account-api-openapi.yml
- filename: nicevois-com-conversion-api-openapi.yml
  format: yaml
  label: NiceVois Conversion API
  slug: nicevois-com-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-conversion-api-openapi.yml
- filename: nicevois-com-discovery-api-openapi.yml
  format: yaml
  label: NiceVois Discovery API
  slug: nicevois-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-discovery-api-openapi.yml
- filename: nicevois-com-free-audio-tools-api-openapi.yml
  format: yaml
  label: NiceVois Free audio tools API
  slug: nicevois-com-free-audio-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-free-audio-tools-api-openapi.yml
- filename: nicevois-com-training-api-openapi.yml
  format: yaml
  label: NiceVois Training API
  slug: nicevois-com-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-training-api-openapi.yml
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
  domain: nicevois.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 10:58:07 2027 GMT
  host: nicevois.com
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
name: NiceVois Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NiceVois, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: NiceVois
provider_slug: nicevois-com
slug: nicevois-com-domain-security
source_filename: nicevois-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nicevois.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:58:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nicevois.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nicevois-com/security/nicevois-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Voice
- Audio
- Machine Learning
- Software-as-a-Service
---
