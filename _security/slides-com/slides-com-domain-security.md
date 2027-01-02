---
api_specs:
- filename: slides-com-account-api-openapi.yml
  format: yaml
  label: Slides Account API
  slug: slides-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-account-api-openapi.yml
- filename: slides-com-browse-decks-api-openapi.yml
  format: yaml
  label: Slides Browse decks API
  slug: slides-com-browse-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-browse-decks-api-openapi.yml
- filename: slides-com-exports-api-openapi.yml
  format: yaml
  label: Slides Exports API
  slug: slides-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-exports-api-openapi.yml
- filename: slides-com-manage-decks-api-openapi.yml
  format: yaml
  label: Slides Manage decks API
  slug: slides-com-manage-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-manage-decks-api-openapi.yml
- filename: slides-com-sharing-api-openapi.yml
  format: yaml
  label: Slides Sharing API
  slug: slides-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-sharing-api-openapi.yml
- filename: slides-com-slides-api-openapi.yml
  format: yaml
  label: Slides Slides API
  slug: slides-com-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-slides-api-openapi.yml
- filename: slides-com-team-api-openapi.yml
  format: yaml
  label: Slides Team API
  slug: slides-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-team-api-openapi.yml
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
  domain: slides.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: slides.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  6 23:59:59 2027 GMT
  host: api.slides.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Slides Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slides, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Slides
provider_slug: slides-com
slug: slides-com-domain-security
source_filename: slides-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slides.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\n- host: api.slides.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: slides.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slides-com/security/slides-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Presentation
- Collaboration
- Artificial Intelligence
- Software-as-a-Service
- Slides
---
