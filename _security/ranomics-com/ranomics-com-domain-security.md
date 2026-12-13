---
api_specs:
- filename: ranomics-com-experiments-api-openapi.yml
  format: yaml
  label: Ranomics Experiments API
  slug: ranomics-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranomics-com/openapi/ranomics-com-experiments-api-openapi.yml
- filename: ranomics-com-quotes-api-openapi.yml
  format: yaml
  label: Ranomics Quotes API
  slug: ranomics-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranomics-com/openapi/ranomics-com-quotes-api-openapi.yml
- filename: ranomics-com-targets-api-openapi.yml
  format: yaml
  label: Ranomics Targets API
  slug: ranomics-com-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranomics-com/openapi/ranomics-com-targets-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: ranomics.com
  spf: true
hosts:
- cert_expires: Jan 11 15:36:19 2027 GMT
  host: ranomics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ranomics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ranomics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ranomics
provider_slug: ranomics-com
slug: ranomics-com-domain-security
source_filename: ranomics-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ranomics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 15:36:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ranomics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ranomics-com/security/ranomics-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- CRO
- Protein Engineering
- Cell Engineering
- Artificial Intelligence
---
