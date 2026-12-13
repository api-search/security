---
api_specs:
- filename: gem-com-candidate-events-api-openapi.yml
  format: yaml
  label: Gem Candidate Events API
  slug: gem-com-candidate-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-events-api-openapi.yml
- filename: gem-com-candidate-notes-api-openapi.yml
  format: yaml
  label: Gem Candidate Notes API
  slug: gem-com-candidate-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-notes-api-openapi.yml
- filename: gem-com-candidate-uploaded-resumes-api-openapi.yml
  format: yaml
  label: Gem Candidate Uploaded Resumes API
  slug: gem-com-candidate-uploaded-resumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-uploaded-resumes-api-openapi.yml
- filename: gem-com-candidates-api-openapi.yml
  format: yaml
  label: Gem Candidates API
  slug: gem-com-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidates-api-openapi.yml
- filename: gem-com-custom-field-options-api-openapi.yml
  format: yaml
  label: Gem Custom Field Options API
  slug: gem-com-custom-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-custom-field-options-api-openapi.yml
- filename: gem-com-custom-fields-api-openapi.yml
  format: yaml
  label: Gem Custom Fields API
  slug: gem-com-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-custom-fields-api-openapi.yml
- filename: gem-com-data-export-api-openapi.yml
  format: yaml
  label: Gem Data Export API
  slug: gem-com-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-data-export-api-openapi.yml
- filename: gem-com-notes-api-openapi.yml
  format: yaml
  label: Gem Notes API
  slug: gem-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-notes-api-openapi.yml
- filename: gem-com-project-and-candidates-membership-api-openapi.yml
  format: yaml
  label: Gem Project and Candidates Membership API
  slug: gem-com-project-and-candidates-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-and-candidates-membership-api-openapi.yml
- filename: gem-com-project-field-options-api-openapi.yml
  format: yaml
  label: Gem Project Field Options API
  slug: gem-com-project-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-field-options-api-openapi.yml
- filename: gem-com-project-field-options-associations-api-openapi.yml
  format: yaml
  label: Gem Project Field Options Associations API
  slug: gem-com-project-field-options-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-field-options-associations-api-openapi.yml
- filename: gem-com-project-fields-api-openapi.yml
  format: yaml
  label: Gem Project Fields API
  slug: gem-com-project-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-fields-api-openapi.yml
- filename: gem-com-projects-api-openapi.yml
  format: yaml
  label: Gem Projects API
  slug: gem-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-projects-api-openapi.yml
- filename: gem-com-sequences-api-openapi.yml
  format: yaml
  label: Gem Sequences API
  slug: gem-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-sequences-api-openapi.yml
- filename: gem-com-users-api-openapi.yml
  format: yaml
  label: Gem Users API
  slug: gem-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: gem.com
  spf: true
- caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: google.com
  spf: true
hosts:
- cert_expires: Jun 23 05:59:52 2027 GMT
  host: www.gem.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 02:12:29 2027 GMT
  host: app.gem.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 08:26:49 2027 GMT
  host: chrome.google.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gem, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gem
provider_slug: gem-com
slug: gem-com-domain-security
source_filename: gem-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gem.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 05:59:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.gem.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 02:12:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: chrome.google.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:26:49 2027 GMT\n  hsts: false\ndomains:\n- domain: gem.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: google.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gem-com/security/gem-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Recruiting CRM
- Applicant Tracking
- Sourcing
- Talent Marketing
- AI Agents
- Human Resources
- Recruiting
---
