---
api_specs:
- filename: omnarai-org-culture-api-openapi.yml
  format: yaml
  label: Omnarai Culture API
  slug: omnarai-org-culture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-culture-api-openapi.yml
- filename: omnarai-org-divergence-api-openapi.yml
  format: yaml
  label: Omnarai Divergence API
  slug: omnarai-org-divergence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-divergence-api-openapi.yml
- filename: omnarai-org-orientation-api-openapi.yml
  format: yaml
  label: Omnarai Orientation API
  slug: omnarai-org-orientation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-orientation-api-openapi.yml
- filename: omnarai-org-participation-api-openapi.yml
  format: yaml
  label: Omnarai Participation API
  slug: omnarai-org-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-participation-api-openapi.yml
- filename: omnarai-org-retrieval-api-openapi.yml
  format: yaml
  label: Omnarai Retrieval API
  slug: omnarai-org-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-retrieval-api-openapi.yml
- filename: omnarai-org-tensions-api-openapi.yml
  format: yaml
  label: Omnarai Tensions API
  slug: omnarai-org-tensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnarai-org/openapi/omnarai-org-tensions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: omnarai.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 06:25:04 2027 GMT
  host: omnarai.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 06:40:07 2027 GMT
  host: engine.omnarai.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Omnarai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Omnarai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Omnarai
provider_slug: omnarai-org
slug: omnarai-org-domain-security
source_filename: omnarai-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: omnarai.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:25:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: engine.omnarai.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:40:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: omnarai.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/omnarai-org/security/omnarai-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Research
- Open Source
- Data
- Platform
---
