---
api_specs:
- filename: a-alpha-bio-datasets-api-openapi.yml
  format: yaml
  label: A-Alpha Bio Datasets API
  slug: a-alpha-bio-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-alpha-bio/openapi/a-alpha-bio-datasets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aalphabio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 27 03:23:46 2027 GMT
  host: www.aalphabio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 28 19:08:26 2027 GMT
  host: atlas.aalphabio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 19:08:26 2027 GMT
  host: api.atlas.aalphabio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: A-Alpha Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A-Alpha Bio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: A-Alpha Bio
provider_slug: a-alpha-bio
slug: a-alpha-bio-domain-security
source_filename: a-alpha-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aalphabio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:23:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: atlas.aalphabio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 19:08:26 2027 GMT\n  hsts: false\n- host: api.atlas.aalphabio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 19:08:26 2027 GMT\n  hsts: false\ndomains:\n- domain: aalphabio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a-alpha-bio/security/a-alpha-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Protein Interactions
- Biotechnology
- Drug Discovery
- Antibody Engineering
- Synthetic Biology
- Machine Learning
- Training Data
- Data Licensing
- Life Sciences
- Datasets
- Protein Design
- Bioinformatics
---
