---
api_specs:
- filename: vlex-anonymization-api-openapi.yml
  format: yaml
  label: vLex Anonymization API
  slug: vlex-anonymization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vlex/openapi/vlex-anonymization-api-openapi.yml
- filename: vlex-citations-api-openapi.yml
  format: yaml
  label: vLex Citations API
  slug: vlex-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vlex/openapi/vlex-citations-api-openapi.yml
- filename: vlex-classification-api-openapi.yml
  format: yaml
  label: vLex Classification API
  slug: vlex-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vlex/openapi/vlex-classification-api-openapi.yml
- filename: vlex-documents-api-openapi.yml
  format: yaml
  label: vLex Documents API
  slug: vlex-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vlex/openapi/vlex-documents-api-openapi.yml
- filename: vlex-search-api-openapi.yml
  format: yaml
  label: vLex Search API
  slug: vlex-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vlex/openapi/vlex-search-api-openapi.yml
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
  dnssec_validated: false
  domain: vlex.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: vlex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 07:08:52 2027 GMT
  host: developer.vlex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  2 15:03:12 2027 GMT
  host: api.vlex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: vLex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vLex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: vLex
provider_slug: vlex
slug: vlex-domain-security
source_filename: vlex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vlex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.vlex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:08:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vlex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 15:03:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vlex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vlex/security/vlex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Classification
- Legal Research
- Legal Tech
- Natural Language Processing
- Privacy
---
