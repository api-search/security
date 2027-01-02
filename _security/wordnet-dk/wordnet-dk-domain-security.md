---
api_specs:
- filename: wordnet-dk-openapi-generated.yml
  format: yaml
  label: DanNet API
  slug: wordnet-dk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordnet-dk/openapi/_ae-authored/wordnet-dk-openapi-generated.yml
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
  domain: wordnet.dk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 08:21:15 2027 GMT
  host: wordnet.dk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DanNet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DanNet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DanNet
provider_slug: wordnet-dk
slug: wordnet-dk-domain-security
source_filename: wordnet-dk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wordnet.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:21:15 2027 GMT\n  hsts: null\ndomains:\n- domain: wordnet.dk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wordnet-dk/security/wordnet-dk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Language
- Lexical
- RDF
- SPARQL
- Danish
---
