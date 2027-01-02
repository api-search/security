---
api_specs:
- filename: prismnetwork-tech-compute-api-openapi.yml
  format: yaml
  label: Prism Network Compute API
  slug: prismnetwork-tech-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismnetwork-tech/openapi/prismnetwork-tech-compute-api-openapi.yml
- filename: prismnetwork-tech-inference-api-openapi.yml
  format: yaml
  label: Prism Network Inference API
  slug: prismnetwork-tech-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismnetwork-tech/openapi/prismnetwork-tech-inference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prismnetwork.tech
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 13:19:02 2027 GMT
  host: prismnetwork.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prism Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prism Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Prism Network
provider_slug: prismnetwork-tech
slug: prismnetwork-tech-domain-security
source_filename: prismnetwork-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prismnetwork.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:19:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prismnetwork.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prismnetwork-tech/security/prismnetwork-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- GPU
- Compute
- Blockchain
- API
---
