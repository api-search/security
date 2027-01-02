---
api_specs:
- filename: university-of-los-andes-colombia-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Los Andes Colombia OAI PMH API
  slug: university-of-los-andes-colombia-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-los-andes-colombia/openapi/university-of-los-andes-colombia-oai-pmh-api-openapi.yml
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
  domain: uniandes.edu.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 18:53:19 2027 GMT
  host: www.uniandes.edu.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 15:04:06 2027 GMT
  host: revistas.uniandes.edu.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 13:27:00 2027 GMT
  host: agora.uniandes.edu.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Los Andes Colombia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Los Andes Colombia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Los Andes Colombia
provider_slug: university-of-los-andes-colombia
slug: university-of-los-andes-colombia-domain-security
source_filename: university-of-los-andes-colombia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uniandes.edu.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:53:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: revistas.uniandes.edu.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:04:06 2027 GMT\n  hsts: false\n- host: agora.uniandes.edu.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 13:27:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uniandes.edu.co\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - google\n  - microsoft\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-los-andes-colombia/security/university-of-los-andes-colombia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Colombia
- Latin America
- Private Research University
- Open Access
- Institutional Repository
- Research Data
- Scholarly Publishing
- OAI-PMH
- Identity Federation
- Library
- Research
---
