---
api_specs:
- filename: ticketmaster-availability-api-openapi.yml
  format: yaml
  label: Ticketmaster Availability API
  slug: ticketmaster-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-availability-api-openapi.yml
- filename: ticketmaster-offerings-api-openapi.yml
  format: yaml
  label: Ticketmaster Offerings API
  slug: ticketmaster-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-offerings-api-openapi.yml
- filename: ticketmaster-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Attractions API
  slug: ticketmaster-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-attractions-api-openapi.yml
- filename: ticketmaster-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Classifications API
  slug: ticketmaster-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-classifications-api-openapi.yml
- filename: ticketmaster-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Events API
  slug: ticketmaster-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-events-api-openapi.yml
- filename: ticketmaster-suggestions-api-openapi.yml
  format: yaml
  label: Ticketmaster Suggestions API
  slug: ticketmaster-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-suggestions-api-openapi.yml
- filename: ticketmaster-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Venues API
  slug: ticketmaster-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-venues-api-openapi.yml
- filename: live-nation-entertainment-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Attractions API
  slug: live-nation-entertainment-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-attractions-api-openapi.yml
- filename: live-nation-entertainment-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Classifications API
  slug: live-nation-entertainment-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-classifications-api-openapi.yml
- filename: live-nation-entertainment-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Events API
  slug: live-nation-entertainment-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-events-api-openapi.yml
- filename: live-nation-entertainment-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Venues API
  slug: live-nation-entertainment-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-venues-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ticketmaster.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: developer.ticketmaster.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  7 13:46:13 2027 GMT
  host: www.ticketmaster.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 15:16:19 2027 GMT
  host: app.ticketmaster.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ticketmaster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ticketmaster, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ticketmaster
provider_slug: ticketmaster
slug: ticketmaster-domain-security
source_filename: ticketmaster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.ticketmaster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: false\n- host: www.ticketmaster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 13:46:13 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: app.ticketmaster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:16:19 2027 GMT\n  hsts: null\ndomains:\n- domain: ticketmaster.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ticketmaster/security/ticketmaster-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Commerce
- Concerts
- Entertainment
- Event
- Sports
- Ticketing
- Venues
---
