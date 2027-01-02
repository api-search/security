---
api_specs:
- filename: kyoto-oai-pmh-api-openapi.yml
  format: yaml
  label: KURENAI OAI-PMH API
  slug: kyoto-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyoto/openapi/kyoto-oai-pmh-api-openapi.yml
- filename: kyoto-rest-api-openapi.yml
  format: yaml
  label: KURENAI DSpace REST API
  slug: kyoto-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyoto/openapi/kyoto-rest-api-openapi.yml
- filename: kyoto-lms-api-openapi.yml
  format: yaml
  label: PandA Learning Support System API (Sakai Entity Broker + IMS LTI)
  slug: kyoto-lms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyoto/openapi/kyoto-lms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kyoto-u.ac.jp
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 27 06:08:08 2027 GMT
  host: www.kyoto-u.ac.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 00:17:40 2027 GMT
  host: repository.kulib.kyoto-u.ac.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 02:53:00 2027 GMT
  host: www.iimc.kyoto-u.ac.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kyoto University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kyoto University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Kyoto University
provider_slug: kyoto
slug: kyoto-domain-security
source_filename: kyoto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kyoto-u.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 06:08:08 2027 GMT\n  hsts: false\n- host: repository.kulib.kyoto-u.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 00:17:40 2027 GMT\n  hsts: false\n- host: www.iimc.kyoto-u.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  9 02:53:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kyoto-u.ac.jp\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kyoto/security/kyoto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Japan
- National University
- Research Repository
- Research Data
- Identity Federation
- LMS
- Open Access
- Research Computing
- Scholarly
---
