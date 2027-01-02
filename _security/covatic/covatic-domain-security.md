---
api_specs:
- filename: covatic-audience-builder-agent-api-openapi.yml
  format: yaml
  label: Covatic Audience Builder Agent API
  slug: covatic-audience-builder-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-audience-builder-agent-api-openapi.yml
- filename: covatic-audience-builder-api-openapi.yml
  format: yaml
  label: Covatic Audience Builder API
  slug: covatic-audience-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-audience-builder-api-openapi.yml
- filename: covatic-auth-api-openapi.yml
  format: yaml
  label: Covatic Auth API
  slug: covatic-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-auth-api-openapi.yml
- filename: covatic-campaigns-api-openapi.yml
  format: yaml
  label: Covatic Campaigns API
  slug: covatic-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-campaigns-api-openapi.yml
- filename: covatic-commons-api-openapi.yml
  format: yaml
  label: Covatic Commons API
  slug: covatic-commons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-commons-api-openapi.yml
- filename: covatic-company-api-openapi.yml
  format: yaml
  label: Covatic Company API
  slug: covatic-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-company-api-openapi.yml
- filename: covatic-event-traits-api-openapi.yml
  format: yaml
  label: Covatic Event Traits API
  slug: covatic-event-traits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-event-traits-api-openapi.yml
- filename: covatic-insights-api-openapi.yml
  format: yaml
  label: Covatic Insights API
  slug: covatic-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-insights-api-openapi.yml
- filename: covatic-notes-api-openapi.yml
  format: yaml
  label: Covatic Notes API
  slug: covatic-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-notes-api-openapi.yml
- filename: covatic-profiles-api-openapi.yml
  format: yaml
  label: Covatic Profiles API
  slug: covatic-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-profiles-api-openapi.yml
- filename: covatic-qa-and-debug-api-openapi.yml
  format: yaml
  label: Covatic QA and Debug API
  slug: covatic-qa-and-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-qa-and-debug-api-openapi.yml
- filename: covatic-retargeting-traits-api-openapi.yml
  format: yaml
  label: Covatic Retargeting Traits API
  slug: covatic-retargeting-traits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-retargeting-traits-api-openapi.yml
- filename: covatic-root-api-openapi.yml
  format: yaml
  label: Covatic Root API
  slug: covatic-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-root-api-openapi.yml
- filename: covatic-seeders-api-openapi.yml
  format: yaml
  label: Covatic Seeders API
  slug: covatic-seeders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-seeders-api-openapi.yml
- filename: covatic-tags-api-openapi.yml
  format: yaml
  label: Covatic Tags API
  slug: covatic-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-tags-api-openapi.yml
- filename: covatic-traits-api-openapi.yml
  format: yaml
  label: Covatic Traits API
  slug: covatic-traits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-traits-api-openapi.yml
- filename: covatic-users-api-openapi.yml
  format: yaml
  label: Covatic Users API
  slug: covatic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-users-api-openapi.yml
- filename: covatic-chat-gpt-api-openapi.yml
  format: yaml
  label: Covatic Chat GPT API
  slug: covatic-chat-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covatic/openapi/covatic-chat-gpt-api-openapi.yml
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
  domain: covatic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: covatic.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 13:14:45 2027 GMT
  host: covatic.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 00:24:14 2027 GMT
  host: prodaudiencebuilderapi.covatic.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Covatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Covatic, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Covatic
provider_slug: covatic
slug: covatic-domain-security
source_filename: covatic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: covatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:14:45 2027 GMT\n  hsts: false\n- host: prodaudiencebuilderapi.covatic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 30 00:24:14 2027 GMT\n  hsts: null\ndomains:\n- domain: covatic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: covatic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/covatic/security/covatic-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AdTech
- Audience Intelligence
- Data Management Platform
- Connected TV
- Privacy
- On-Device Processing
- Attribution
- Audio
- Campaigns
- Retargeting
- Publishing
- Broadcasting
- Media
- B Corp
- United Kingdom
---
