---
api_specs:
- filename: genvax-technologies-secure-api-openapi.yml
  format: yaml
  label: Genvax Technologies Secure API
  slug: genvax-technologies-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-secure-api-openapi.yml
- filename: genvax-technologies-sequences-api-openapi.yml
  format: yaml
  label: Genvax Technologies Sequences API
  slug: genvax-technologies-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-sequences-api-openapi.yml
- filename: genvax-technologies-status-api-openapi.yml
  format: yaml
  label: Genvax Technologies Status API
  slug: genvax-technologies-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-status-api-openapi.yml
- filename: genvax-technologies-unsecure-api-openapi.yml
  format: yaml
  label: Genvax Technologies Unsecure API
  slug: genvax-technologies-unsecure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-unsecure-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: genvax.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 04:49:51 2027 GMT
  host: genvax.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Genvax Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genvax Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Genvax Technologies
provider_slug: genvax-technologies
slug: genvax-technologies-domain-security
source_filename: genvax-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genvax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:49:51 2027 GMT\n  hsts: null\ndomains:\n- domain: genvax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genvax-technologies/security/genvax-technologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- mRNA Vaccines
- Animal Health
- Livestock
- Biotechnology
---
