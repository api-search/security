---
api_specs:
- filename: us-army-articles-api-openapi.yml
  format: yaml
  label: US Army Articles API
  slug: us-army-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-army/openapi/us-army-articles-api-openapi.yml
- filename: us-army-events-api-openapi.yml
  format: yaml
  label: US Army Events API
  slug: us-army-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-army/openapi/us-army-events-api-openapi.yml
- filename: us-army-news-api-openapi.yml
  format: yaml
  label: US Army News API
  slug: us-army-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-army/openapi/us-army-news-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: army.mil
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
hosts:
- cert_expires: Jun  5 14:37:59 2027 GMT
  host: www.army.mil
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 14:37:59 2027 GMT
  host: api.army.mil
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: US Army Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Army, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US Army
provider_slug: us-army
slug: us-army-domain-security
source_filename: us-army-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.army.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 14:37:59 2027 GMT\n  hsts: null\n- host: api.army.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 14:37:59 2027 GMT\n  hsts: null\ndomains:\n- domain: army.mil\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-army/security/us-army-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Army
- Federal Government
- Military
- Defense
- Open Data
- News
---
