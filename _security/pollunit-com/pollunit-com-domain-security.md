---
api_specs:
- filename: pollunit-com-options-api-openapi.yml
  format: yaml
  label: Pollunit Options API
  slug: pollunit-com-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-options-api-openapi.yml
- filename: pollunit-com-polls-api-openapi.yml
  format: yaml
  label: Pollunit Polls API
  slug: pollunit-com-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-polls-api-openapi.yml
- filename: pollunit-com-voters-api-openapi.yml
  format: yaml
  label: Pollunit Voters API
  slug: pollunit-com-voters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-voters-api-openapi.yml
- filename: pollunit-com-votes-api-openapi.yml
  format: yaml
  label: Pollunit Votes API
  slug: pollunit-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-votes-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pollunit.com
  spf: true
hosts:
- cert_expires: Feb 17 18:01:55 2027 GMT
  host: pollunit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pollunit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pollunit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pollunit
provider_slug: pollunit-com
slug: pollunit-com-domain-security
source_filename: pollunit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pollunit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 18:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pollunit.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pollunit-com/security/pollunit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Polling
- Surveys
- Online Voting
- Software-as-a-Service
- Community
---
