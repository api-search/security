---
api_specs:
- filename: listdrop-co-discovery-api-openapi.yml
  format: yaml
  label: ListDrop Discovery API
  slug: listdrop-co-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-discovery-api-openapi.yml
- filename: listdrop-co-feedback-api-openapi.yml
  format: yaml
  label: ListDrop Feedback API
  slug: listdrop-co-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-feedback-api-openapi.yml
- filename: listdrop-co-lists-api-openapi.yml
  format: yaml
  label: ListDrop Lists API
  slug: listdrop-co-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-lists-api-openapi.yml
- filename: listdrop-co-read-api-openapi.yml
  format: yaml
  label: ListDrop Read API
  slug: listdrop-co-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-read-api-openapi.yml
- filename: listdrop-co-webhooks-api-openapi.yml
  format: yaml
  label: ListDrop Webhooks API
  slug: listdrop-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listdrop-co/openapi/listdrop-co-webhooks-api-openapi.yml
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
  domain: listdrop.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 00:11:15 2027 GMT
  host: listdrop.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 14:14:45 2027 GMT
  host: www.listdrop.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ListDrop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ListDrop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ListDrop
provider_slug: listdrop-co
slug: listdrop-co-domain-security
source_filename: listdrop-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: listdrop.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:11:15 2027 GMT\n  hsts: false\n- host: www.listdrop.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:14:45 2027 GMT\n  hsts: false\ndomains:\n- domain: listdrop.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/listdrop-co/security/listdrop-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social
- List
- Community
- Artificial Intelligence
- Platform
---
