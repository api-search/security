---
api_specs:
- filename: datamuse-words-api-openapi.yml
  format: yaml
  label: Datamuse Words API
  slug: datamuse-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datamuse/openapi/datamuse-words-api-openapi.yml
- filename: datamuse-pets-api-openapi.yml
  format: yaml
  label: Datamuse Pets API
  slug: datamuse-pets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datamuse/openapi/datamuse-pets-api-openapi.yml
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
  domain: datamuse.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: www.datamuse.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.datamuse.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Datamuse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datamuse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Datamuse
provider_slug: datamuse
slug: datamuse-domain-security
source_filename: datamuse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datamuse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: false\n- host: api.datamuse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: datamuse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datamuse/security/datamuse-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Word Finding
- Lexical Search
- Natural-Language
- Vocabulary
- Synonyms
- Antonyms
- Rhymes
- Phonetics
- Semantic Search
- Reverse Dictionary
- Autocomplete
- Wordplay
- Creative Writing
- Vocabulary Apps
- Word Games
- Linguistics
- Open Source Projects
- Public APIs
---
