---
api_specs:
- filename: vast-space-openapi.yml
  format: yaml
  label: Vast Haven-1 Station
  slug: haven-1-station
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-space/openapi/_original/vast-space-openapi.yml
- filename: vast-space-openapi.yml
  format: yaml
  label: Vast Haven-2 Station
  slug: haven-2-station
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-space/openapi/_original/vast-space-openapi.yml
- filename: vast-space-openapi.yml
  format: yaml
  label: Vast Haven-1 Lab
  slug: haven-1-lab
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-space/openapi/_original/vast-space-openapi.yml
- filename: vast-space-openapi.yml
  format: yaml
  label: Vast Payload & Research Opportunities
  slug: payload-research-opportunities
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-space/openapi/_original/vast-space-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: vastspace.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 27 12:44:17 2027 GMT
  host: www.vastspace.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Vast
provider_slug: vast-space
slug: vast-space-domain-security
source_filename: vast-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vastspace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:44:17 2027 GMT\n  hsts: false\ndomains:\n- domain: vastspace.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vast-space/security/vast-space-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Space
- Aerospace
- Space Station
- Human Spaceflight
- Microgravity
- Research
- Informational
---
