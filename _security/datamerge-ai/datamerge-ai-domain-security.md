---
api_specs:
- filename: datamerge-ai-openapi-generated.yml
  format: yaml
  label: DataMerge API
  slug: datamerge-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datamerge-ai/openapi/_ae-authored/datamerge-ai-openapi-generated.yml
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
  domain: datamerge.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Mar 12 06:47:41 2027 GMT
  host: datamerge.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 06:52:59 2027 GMT
  host: www.datamerge.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.datamerge.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DataMerge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataMerge, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataMerge
provider_slug: datamerge-ai
slug: datamerge-ai-domain-security
source_filename: datamerge-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datamerge.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 06:47:41 2027 GMT\n  hsts: false\n- host: www.datamerge.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 06:52:59 2027 GMT\n  hsts: false\n- host: api.datamerge.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: datamerge.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datamerge-ai/security/datamerge-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Enrichment
- B2B
- Contact Data
- Company Data
---
