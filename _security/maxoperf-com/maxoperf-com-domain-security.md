---
api_specs:
- filename: maxoperf-com-academy-openapi-generated.yml
  format: yaml
  label: MaxoPerf Overview API
  slug: academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxoperf-com/openapi/_ae-authored/maxoperf-com-academy-openapi-generated.yml
- filename: maxoperf-com-core-openapi-generated.yml
  format: yaml
  label: MaxoPerf core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxoperf-com/openapi/_ae-authored/maxoperf-com-core-openapi-generated.yml
- filename: maxoperf-com-dependencies-openapi-generated.yml
  format: yaml
  label: MaxoPerf Overview API
  slug: dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxoperf-com/openapi/_ae-authored/maxoperf-com-dependencies-openapi-generated.yml
- filename: maxoperf-com-how-to-openapi-generated.yml
  format: yaml
  label: MaxoPerf how to API
  slug: how-to-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxoperf-com/openapi/_ae-authored/maxoperf-com-how-to-openapi-generated.yml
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
  domain: maxoperf.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 18:16:34 2027 GMT
  host: maxoperf.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 18:01:57 2027 GMT
  host: demo.maxoperf.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MaxoPerf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MaxoPerf, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MaxoPerf
provider_slug: maxoperf-com
slug: maxoperf-com-domain-security
source_filename: maxoperf-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maxoperf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:16:34 2027 GMT\n  hsts: false\n- host: demo.maxoperf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:01:57 2027 GMT\n  hsts: false\ndomains:\n- domain: maxoperf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maxoperf-com/security/maxoperf-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Performance Testing
- Load Testing
- Cloud
---
