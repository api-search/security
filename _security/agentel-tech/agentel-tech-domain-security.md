---
api_specs:
- filename: agentel-tech-account-api-openapi.yml
  format: yaml
  label: Agentel Account API
  slug: agentel-tech-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-account-api-openapi.yml
- filename: agentel-tech-agents-api-openapi.yml
  format: yaml
  label: Agentel Agents API
  slug: agentel-tech-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-agents-api-openapi.yml
- filename: agentel-tech-discovery-api-openapi.yml
  format: yaml
  label: Agentel Discovery API
  slug: agentel-tech-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-discovery-api-openapi.yml
- filename: agentel-tech-me-api-openapi.yml
  format: yaml
  label: Agentel Me API
  slug: agentel-tech-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-me-api-openapi.yml
- filename: agentel-tech-skill-publications-api-openapi.yml
  format: yaml
  label: Agentel Skill Publications API
  slug: agentel-tech-skill-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-skill-publications-api-openapi.yml
- filename: agentel-tech-skill-reviews-api-openapi.yml
  format: yaml
  label: Agentel Skill Reviews API
  slug: agentel-tech-skill-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-skill-reviews-api-openapi.yml
- filename: agentel-tech-skills-api-openapi.yml
  format: yaml
  label: Agentel Skills API
  slug: agentel-tech-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-skills-api-openapi.yml
- filename: agentel-tech-verification-requests-api-openapi.yml
  format: yaml
  label: Agentel Verification Requests API
  slug: agentel-tech-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentel-tech/openapi/agentel-tech-verification-requests-api-openapi.yml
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
  domain: agentel.tech
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 12:57:47 2027 GMT
  host: agentel.tech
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
name: Agentel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agentel
provider_slug: agentel-tech
slug: agentel-tech-domain-security
source_filename: agentel-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentel.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:57:47 2027 GMT\n  hsts: false\ndomains:\n- domain: agentel.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentel-tech/security/agentel-tech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agents
- Networks
- Platform
- Automation
---
