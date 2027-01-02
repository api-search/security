---
api_specs:
- filename: ulb-group-api-openapi.yml
  format: yaml
  label: Université libre de Bruxelles Group API
  slug: ulb-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ulb/openapi/ulb-group-api-openapi.yml
- filename: ulb-oai-pmh-api-openapi.yml
  format: yaml
  label: Université libre de Bruxelles OAI PMH API
  slug: ulb-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ulb/openapi/ulb-oai-pmh-api-openapi.yml
- filename: ulb-scholar-api-openapi.yml
  format: yaml
  label: Université libre de Bruxelles Scholar API
  slug: ulb-scholar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ulb/openapi/ulb-scholar-api-openapi.yml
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
  domain: ulb.be
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ulb.ac.be
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 12 14:41:31 2027 GMT
  host: www.ulb.be
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: difusion.ulb.ac.be
  https: false
  https_record:
    present: false
- cert_expires: May 13 02:08:23 2027 GMT
  host: auth.ulb.be
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Université libre de Bruxelles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Université libre de Bruxelles, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Université libre de Bruxelles
provider_slug: ulb
slug: ulb-domain-security
source_filename: ulb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ulb.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: difusion.ulb.ac.be\n  https_record:\n    present: false\n  https: false\n- host: auth.ulb.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 02:08:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: ulb.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ulb.ac.be\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ulb/security/ulb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Belgium
- Europe
- Research
- Research Data
- Institutional Repository
- Open Access
- Identity Federation
- OAI-PMH
- Library
---
