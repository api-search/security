---
api_specs:
- filename: skillrepo-dev-auth-api-openapi.yml
  format: yaml
  label: SkillRepo Auth API
  slug: skillrepo-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-auth-api-openapi.yml
- filename: skillrepo-dev-catalog-api-openapi.yml
  format: yaml
  label: SkillRepo Catalog API
  slug: skillrepo-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-catalog-api-openapi.yml
- filename: skillrepo-dev-content-api-openapi.yml
  format: yaml
  label: SkillRepo Content API
  slug: skillrepo-dev-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-content-api-openapi.yml
- filename: skillrepo-dev-library-api-openapi.yml
  format: yaml
  label: SkillRepo Library API
  slug: skillrepo-dev-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-library-api-openapi.yml
- filename: skillrepo-dev-skills-api-openapi.yml
  format: yaml
  label: SkillRepo Skills API
  slug: skillrepo-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-skills-api-openapi.yml
- filename: skillrepo-dev-system-api-openapi.yml
  format: yaml
  label: SkillRepo System API
  slug: skillrepo-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skillrepo.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 18:11:57 2027 GMT
  host: skillrepo.dev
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
name: SkillRepo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SkillRepo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SkillRepo
provider_slug: skillrepo-dev
slug: skillrepo-dev-domain-security
source_filename: skillrepo-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillrepo.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:11:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: skillrepo.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillrepo-dev/security/skillrepo-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Developer Tools
- Governance
- Registry
---
