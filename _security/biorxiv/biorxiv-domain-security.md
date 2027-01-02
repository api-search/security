---
api_specs:
- filename: biorxiv-details-api-openapi.yml
  format: yaml
  label: bioRxiv Details API
  slug: biorxiv-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-details-api-openapi.yml
- filename: biorxiv-funder-api-openapi.yml
  format: yaml
  label: bioRxiv Funder API
  slug: biorxiv-funder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-funder-api-openapi.yml
- filename: biorxiv-pub-api-openapi.yml
  format: yaml
  label: bioRxiv Pub API
  slug: biorxiv-pub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-pub-api-openapi.yml
- filename: biorxiv-publisher-api-openapi.yml
  format: yaml
  label: bioRxiv Publisher API
  slug: biorxiv-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-publisher-api-openapi.yml
- filename: biorxiv-pubs-api-openapi.yml
  format: yaml
  label: bioRxiv Pubs API
  slug: biorxiv-pubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-pubs-api-openapi.yml
- filename: biorxiv-sum-api-openapi.yml
  format: yaml
  label: bioRxiv Sum API
  slug: biorxiv-sum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-sum-api-openapi.yml
- filename: biorxiv-usage-api-openapi.yml
  format: yaml
  label: bioRxiv Usage API
  slug: biorxiv-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-usage-api-openapi.yml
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
  domain: biorxiv.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 27 09:33:33 2027 GMT
  host: www.biorxiv.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 12:21:15 2027 GMT
  host: api.biorxiv.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: bioRxiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for bioRxiv, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: bioRxiv
provider_slug: biorxiv
slug: biorxiv-domain-security
source_filename: biorxiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.biorxiv.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:33:33 2027 GMT\n  hsts: false\n- host: api.biorxiv.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:21:15 2027 GMT\n  hsts: false\ndomains:\n- domain: biorxiv.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/biorxiv/security/biorxiv-domain-security.yml
summary_line: TLSv1.3
tags:
- Biology
- Preprints
- Research
- Open Access
- Life Sciences
- Scientific Publications
- Research Repository
---
