---
api_specs:
- filename: actava-models-api-openapi.yml
  format: yaml
  label: Actava.ai Models API
  slug: actava-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actava/openapi/actava-models-api-openapi.yml
- filename: actava-chat-completions-api-openapi.yml
  format: yaml
  label: Actava.ai Chat Completions API
  slug: actava-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actava/openapi/actava-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:operations@actava.ai"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: actava.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 14:18:50 2027 GMT
  host: actava.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 15:37:01 2027 GMT
  host: www.actava.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 01:34:29 2027 GMT
  host: inference.actava.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Actava.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Actava.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Actava.ai
provider_slug: actava
slug: actava-domain-security
source_filename: actava-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: actava.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:18:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.actava.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:37:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: inference.actava.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 01:34:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: actava.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:operations@actava.ai\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/actava/security/actava-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Healthcare
- Machine Learning
- Platform
---
