---
api_specs:
- filename: mutualintro-com-brief-api-openapi.yml
  format: yaml
  label: Mutual Brief API
  slug: mutualintro-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-brief-api-openapi.yml
- filename: mutualintro-com-candidates-api-openapi.yml
  format: yaml
  label: Mutual Candidates API
  slug: mutualintro-com-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-candidates-api-openapi.yml
- filename: mutualintro-com-flag-api-openapi.yml
  format: yaml
  label: Mutual Flag API
  slug: mutualintro-com-flag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-flag-api-openapi.yml
- filename: mutualintro-com-flags-api-openapi.yml
  format: yaml
  label: Mutual Flags API
  slug: mutualintro-com-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-flags-api-openapi.yml
- filename: mutualintro-com-intros-api-openapi.yml
  format: yaml
  label: Mutual Intros API
  slug: mutualintro-com-intros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-intros-api-openapi.yml
- filename: mutualintro-com-invite-api-openapi.yml
  format: yaml
  label: Mutual Invite API
  slug: mutualintro-com-invite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-invite-api-openapi.yml
- filename: mutualintro-com-invites-api-openapi.yml
  format: yaml
  label: Mutual Invites API
  slug: mutualintro-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-invites-api-openapi.yml
- filename: mutualintro-com-matches-api-openapi.yml
  format: yaml
  label: Mutual Matches API
  slug: mutualintro-com-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-matches-api-openapi.yml
- filename: mutualintro-com-mutual-api-api-openapi.yml
  format: yaml
  label: Mutual Mutual API
  slug: mutualintro-com-mutual-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-mutual-api-api-openapi.yml
- filename: mutualintro-com-recover-api-openapi.yml
  format: yaml
  label: Mutual Recover API
  slug: mutualintro-com-recover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-recover-api-openapi.yml
- filename: mutualintro-com-register-api-openapi.yml
  format: yaml
  label: Mutual Register API
  slug: mutualintro-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-register-api-openapi.yml
- filename: mutualintro-com-report-api-openapi.yml
  format: yaml
  label: Mutual Report API
  slug: mutualintro-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-report-api-openapi.yml
- filename: mutualintro-com-rotate-key-api-openapi.yml
  format: yaml
  label: Mutual Rotate Key API
  slug: mutualintro-com-rotate-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-rotate-key-api-openapi.yml
- filename: mutualintro-com-twin-api-openapi.yml
  format: yaml
  label: Mutual Twin API
  slug: mutualintro-com-twin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutualintro-com/openapi/mutualintro-com-twin-api-openapi.yml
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
  domain: mutualintro.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 07:55:57 2027 GMT
  host: mutualintro.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mutual Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mutual, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mutual
provider_slug: mutualintro-com
slug: mutualintro-com-domain-security
source_filename: mutualintro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mutualintro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:55:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mutualintro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mutualintro-com/security/mutualintro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Networking
- Platform
- Startups
- Professional
---
