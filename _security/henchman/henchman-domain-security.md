---
api_specs:
- filename: henchman-openapi.yml
  format: yaml
  label: Henchman Clause and Definition Search
  slug: clause-and-definition-search
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henchman/openapi/_original/henchman-openapi.yml
- filename: henchman-openapi.yml
  format: yaml
  label: Henchman Knowledge Base
  slug: knowledge-base
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henchman/openapi/_original/henchman-openapi.yml
- filename: henchman-openapi.yml
  format: yaml
  label: Henchman Integrations
  slug: integrations
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henchman/openapi/_original/henchman-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: henchman.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - slack
hosts:
- host: www.henchman.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1130)'
- host: henchman.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1130)'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Henchman Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Henchman, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Henchman
provider_slug: henchman
slug: henchman-domain-security
source_filename: henchman-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.henchman.io\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    (_ssl.c:1130)'\n  hsts: null\n- host: henchman.io\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: henchman.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/henchman/security/henchman-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Legal
- Legal Tech
- Contract Drafting
- Clause Search
- Knowledge Management
- Artificial Intelligence
---
