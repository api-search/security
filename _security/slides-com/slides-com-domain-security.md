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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: slides.com
  spf: true
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: slides.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Slides Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slides, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Slides
provider_slug: slides-com
slug: slides-com-domain-security
source_filename: slides-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slides.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: slides.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slides-com/security/slides-com-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Presentation
- Collaboration
- Artificial Intelligence
- Software-as-a-Service
- Slides
---
