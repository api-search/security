---
api_specs:
- filename: dexterity-games-api-openapi.yml
  format: yaml
  label: Dexterity Games API
  slug: dexterity-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexterity/openapi/dexterity-games-api-openapi.yml
- filename: dexterity-leaderboard-api-openapi.yml
  format: yaml
  label: Dexterity Leaderboard API
  slug: dexterity-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexterity/openapi/dexterity-leaderboard-api-openapi.yml
- filename: dexterity-players-api-openapi.yml
  format: yaml
  label: Dexterity Players API
  slug: dexterity-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexterity/openapi/dexterity-players-api-openapi.yml
- filename: dexterity-system-api-openapi.yml
  format: yaml
  label: Dexterity System API
  slug: dexterity-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexterity/openapi/dexterity-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "comodoca.com"
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dexterity.ai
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
  - google
  - microsoft
  - openai
  - twilio
hosts:
- cert_expires: Mar 13 04:32:39 2027 GMT
  host: www.dexterity.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 12:42:10 2027 GMT
  host: dexterity.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dexterity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dexterity, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dexterity
provider_slug: dexterity
slug: dexterity-domain-security
source_filename: dexterity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dexterity.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 04:32:39 2027 GMT\n  hsts: false\n- host: dexterity.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 12:42:10 2027 GMT\n  hsts: false\ndomains:\n- domain: dexterity.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dexterity/security/dexterity-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Physical AI
- Industrial Robotics
- Robotics
- Warehouse Automation
- Logistics
- Manufacturing
- World Model
- Foresight
- Mech
- Dual-Arm
- Truck Loading
- Palletizing
- Depalletizing
- Singulation
- Research API
- Packing Challenge
---
