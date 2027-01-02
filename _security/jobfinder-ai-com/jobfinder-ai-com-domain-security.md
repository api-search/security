---
api_specs:
- filename: jobfinder-ai-com-companies-api-openapi.yml
  format: yaml
  label: Jobfinder AI Companies API
  slug: jobfinder-ai-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobfinder-ai-com/openapi/jobfinder-ai-com-companies-api-openapi.yml
- filename: jobfinder-ai-com-discovery-api-openapi.yml
  format: yaml
  label: Jobfinder AI Discovery API
  slug: jobfinder-ai-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobfinder-ai-com/openapi/jobfinder-ai-com-discovery-api-openapi.yml
- filename: jobfinder-ai-com-jobs-api-openapi.yml
  format: yaml
  label: Jobfinder AI Jobs API
  slug: jobfinder-ai-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobfinder-ai-com/openapi/jobfinder-ai-com-jobs-api-openapi.yml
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
  domain: jobfinder-ai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Feb 25 11:48:50 2027 GMT
  host: jobfinder-ai.com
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
- cert_expires: Feb  8 19:06:59 2027 GMT
  host: www.jobfinder-ai.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Jobfinder AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jobfinder AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jobfinder AI
provider_slug: jobfinder-ai-com
slug: jobfinder-ai-com-domain-security
source_filename: jobfinder-ai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jobfinder-ai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:48:50 2027 GMT\n  hsts: false\n- host: www.jobfinder-ai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:06:59 2027 GMT\n  hsts: false\ndomains:\n- domain: jobfinder-ai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jobfinder-ai-com/security/jobfinder-ai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Job Search
- Automation
- Recruiting
- Software-as-a-Service
- Company
---
