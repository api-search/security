---
description: ''
domains:
- bimi: false
  caa:
  - nkd-production-edbfbsbqg3gugnhs.a01.azurefd.net.
  - mr-a01.tm-azurefd.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: data.gov.cz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: data.gov.cz
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''data.gov.cz'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Národní katalog otevřených dat (data.gov.cz) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Národní katalog otevřených dat (data.gov.cz), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Národní katalog otevřených dat (data.gov.cz)
provider_slug: open-government-czech-republic
slug: open-government-czech-republic-domain-security
source_filename: open-government-czech-republic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: data.gov.cz\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''data.gov.cz'\n  hsts: null\ndomains:\n- domain: data.gov.cz\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - nkd-production-edbfbsbqg3gugnhs.a01.azurefd.net.\n  - mr-a01.tm-azurefd.net.\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-government-czech-republic/security/open-government-czech-republic-domain-security.yml
summary_line: DNSSEC
tags:
- Government
- Open Data
- Czech Republic
- DCAT
- SPARQL
- GraphQL
- Linked Data
- Public APIs
---
