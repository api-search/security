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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ranomics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 12:51:15 2027 GMT
  host: ranomics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 19:32:12 2027 GMT
  host: www.ranomics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 12:16:26 2027 GMT
  host: tools.ranomics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ranomics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ranomics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ranomics
provider_slug: ranomics-com
slug: ranomics-com-domain-security
source_filename: ranomics-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ranomics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 12:51:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.ranomics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:32:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: tools.ranomics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 12:16:26 2027 GMT\n  hsts: false\ndomains:\n- domain: ranomics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ranomics-com/security/ranomics-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- CRO
- Protein Engineering
- Cell Engineering
- Artificial Intelligence
---
