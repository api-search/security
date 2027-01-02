---
api_specs:
- filename: project-feldspar-com-healthz-api-openapi.yml
  format: yaml
  label: Project Feldspar Healthz API
  slug: project-feldspar-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project-feldspar-com/openapi/project-feldspar-com-healthz-api-openapi.yml
- filename: project-feldspar-com-scan-api-openapi.yml
  format: yaml
  label: Project Feldspar Scan API
  slug: project-feldspar-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project-feldspar-com/openapi/project-feldspar-com-scan-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: project-feldspar.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 21:23:21 2027 GMT
  host: project-feldspar.com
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
name: Project Feldspar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Project Feldspar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Project Feldspar
provider_slug: project-feldspar-com
slug: project-feldspar-com-domain-security
source_filename: project-feldspar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: project-feldspar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:23:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: project-feldspar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/project-feldspar-com/security/project-feldspar-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Code Audits
- Security
- AI Tools
- GitHub
- GitLab
- Software-as-a-Service
---
