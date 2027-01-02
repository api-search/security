---
api_specs:
- filename: assertible-triggers-api-openapi.yml
  format: yaml
  label: Assertible API
  slug: assertible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assertible/openapi/assertible-triggers-api-openapi.yml
- filename: assertible-deployments-api-openapi.yml
  format: yaml
  label: Assertible Deployments API
  slug: assertible-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assertible/openapi/assertible-deployments-api-openapi.yml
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
  domain: assertible.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  5 01:06:28 2027 GMT
  host: assertible.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Assertible Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Assertible, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Assertible
provider_slug: assertible
slug: assertible-domain-security
source_filename: assertible-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: assertible.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  5 01:06:28 2027 GMT\n  hsts: false\ndomains:\n- domain: assertible.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assertible/security/assertible-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- API Testing
- Monitoring
- Quality Assurance
- Testing
- CI/CD
- Developer Tools
---
