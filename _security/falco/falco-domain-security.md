---
api_specs:
- filename: falco-health-api-openapi.yml
  format: yaml
  label: Falco Health API
  slug: falco-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falco/openapi/falco-health-api-openapi.yml
- filename: falco-rules-api-openapi.yml
  format: yaml
  label: Falco Rules API
  slug: falco-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falco/openapi/falco-rules-api-openapi.yml
- filename: falco-version-api-openapi.yml
  format: yaml
  label: Falco Version API
  slug: falco-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falco/openapi/falco-version-api-openapi.yml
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
  domain: falco.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 18:42:15 2027 GMT
  host: falco.org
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
name: Falco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Falco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Falco
provider_slug: falco
slug: falco-domain-security
source_filename: falco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: falco.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:42:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: falco.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/falco/security/falco-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- eBPF
- Runtime Security
- Security
- Threat Detection
---
