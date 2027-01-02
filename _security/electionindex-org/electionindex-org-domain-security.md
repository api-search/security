---
api_specs:
- filename: electionindex-org-authorities-api-openapi.yml
  format: yaml
  label: Global Election Index Authorities API
  slug: electionindex-org-authorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-authorities-api-openapi.yml
- filename: electionindex-org-check-api-openapi.yml
  format: yaml
  label: Global Election Index Check API
  slug: electionindex-org-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-check-api-openapi.yml
- filename: electionindex-org-corrections-api-openapi.yml
  format: yaml
  label: Global Election Index Corrections API
  slug: electionindex-org-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-corrections-api-openapi.yml
- filename: electionindex-org-countries-api-openapi.yml
  format: yaml
  label: Global Election Index Countries API
  slug: electionindex-org-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-countries-api-openapi.yml
- filename: electionindex-org-discovered-api-openapi.yml
  format: yaml
  label: Global Election Index Discovered API
  slug: electionindex-org-discovered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-discovered-api-openapi.yml
- filename: electionindex-org-elections-api-openapi.yml
  format: yaml
  label: Global Election Index Elections API
  slug: electionindex-org-elections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-elections-api-openapi.yml
- filename: electionindex-org-health-api-openapi.yml
  format: yaml
  label: Global Election Index Health API
  slug: electionindex-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-health-api-openapi.yml
- filename: electionindex-org-poll-blackouts-api-openapi.yml
  format: yaml
  label: Global Election Index Poll Blackouts API
  slug: electionindex-org-poll-blackouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-poll-blackouts-api-openapi.yml
- filename: electionindex-org-pollsters-api-openapi.yml
  format: yaml
  label: Global Election Index Pollsters API
  slug: electionindex-org-pollsters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-pollsters-api-openapi.yml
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
  domain: electionindex.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 19:02:55 2027 GMT
  host: electionindex.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Global Election Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Global Election Index, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Global Election Index
provider_slug: electionindex-org
slug: electionindex-org-domain-security
source_filename: electionindex-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: electionindex.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 19:02:55 2027 GMT\n  hsts: false\ndomains:\n- domain: electionindex.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/electionindex-org/security/electionindex-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data
- Elections
- Transparency
- Open Data
---
