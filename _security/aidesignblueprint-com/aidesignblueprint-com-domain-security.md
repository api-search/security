---
api_specs:
- filename: aidesignblueprint-com-openapi-generated.yml
  format: yaml
  label: AI Design Blueprint API
  slug: aidesignblueprint-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aidesignblueprint-com/openapi/_ae-authored/aidesignblueprint-com-openapi-generated.yml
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
  domain: aidesignblueprint.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 19:42:19 2027 GMT
  host: aidesignblueprint.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Design Blueprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Design Blueprint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AI Design Blueprint
provider_slug: aidesignblueprint-com
slug: aidesignblueprint-com-domain-security
source_filename: aidesignblueprint-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aidesignblueprint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:42:19 2027 GMT\n  hsts: false\ndomains:\n- domain: aidesignblueprint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aidesignblueprint-com/security/aidesignblueprint-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- AI Agents
- Design
- Platform
- Blueprints
---
