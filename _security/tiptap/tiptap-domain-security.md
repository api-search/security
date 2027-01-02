---
api_specs:
- filename: tiptap-collaboration-openapi-generated.yml
  format: yaml
  label: Tiptap Documents REST API
  slug: tiptap-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiptap/openapi/_ae-authored/tiptap-collaboration-openapi-generated.yml
- filename: tiptap-ai-openapi-generated.yml
  format: yaml
  label: Tiptap Server AI Toolkit REST API
  slug: tiptap-ai-toolkit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiptap/openapi/_ae-authored/tiptap-ai-openapi-generated.yml
- filename: tiptap-v2-openapi-generated.yml
  format: yaml
  label: Tiptap Collaboration API (2.x documentation)
  slug: v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiptap/openapi/_ae-authored/tiptap-v2-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tiptap.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 27 07:09:25 2027 GMT
  host: tiptap.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tiptap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiptap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tiptap
provider_slug: tiptap
slug: tiptap-domain-security
source_filename: tiptap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tiptap.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:09:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tiptap.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiptap/security/tiptap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Rich Text Editor
- Collaboration
- Document Conversion
- Documents
- Comments
- AI Agents
- Open Source
- Developer Tools
- Real-Time
---
