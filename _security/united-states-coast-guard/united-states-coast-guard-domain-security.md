---
api_specs:
- filename: united-states-coast-guard-equipment-api-openapi.yml
  format: yaml
  label: United States Coast Guard Equipment API
  slug: united-states-coast-guard-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-coast-guard/openapi/united-states-coast-guard-equipment-api-openapi.yml
- filename: united-states-coast-guard-incident-reports-api-openapi.yml
  format: yaml
  label: United States Coast Guard Incident Reports API
  slug: united-states-coast-guard-incident-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-coast-guard/openapi/united-states-coast-guard-incident-reports-api-openapi.yml
- filename: united-states-coast-guard-port-state-information-api-openapi.yml
  format: yaml
  label: United States Coast Guard Port State Information API
  slug: united-states-coast-guard-port-state-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-coast-guard/openapi/united-states-coast-guard-port-state-information-api-openapi.yml
- filename: united-states-coast-guard-vessel-documentation-api-openapi.yml
  format: yaml
  label: United States Coast Guard Vessel Documentation API
  slug: united-states-coast-guard-vessel-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-coast-guard/openapi/united-states-coast-guard-vessel-documentation-api-openapi.yml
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
  dnssec_validated: true
  domain: uscg.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uscg.mil
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.navcen.uscg.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 21 17:46:40 2027 GMT
  host: cgmix.uscg.mil
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: United States Coast Guard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United States Coast Guard, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: United States Coast Guard
provider_slug: united-states-coast-guard
slug: united-states-coast-guard-domain-security
source_filename: united-states-coast-guard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.navcen.uscg.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: null\n- host: cgmix.uscg.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 21 17:46:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uscg.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: uscg.mil\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-states-coast-guard/security/united-states-coast-guard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Maritime Safety
- Vessel Documentation
- Emergency Response
- Law Enforcement
---
