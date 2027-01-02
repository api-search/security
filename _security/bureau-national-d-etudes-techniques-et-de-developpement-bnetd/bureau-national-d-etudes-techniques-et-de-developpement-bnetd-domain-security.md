---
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
  domain: bnetd.ci
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.bnetd.ci
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bureau National d'Etudes Techniques et de Developpement (BNETD) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bureau National d''Etudes Techniques et de Developpement (BNETD), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bureau National d'Etudes Techniques et de Developpement (BNETD)
provider_slug: bureau-national-d-etudes-techniques-et-de-developpement-bnetd
slug: bureau-national-d-etudes-techniques-et-de-developpement-bnetd-domain-security
source_filename: bureau-national-d-etudes-techniques-et-de-developpement-bnetd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bnetd.ci\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: bnetd.ci\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bureau-national-d-etudes-techniques-et-de-developpement-bnetd/security/bureau-national-d-etudes-techniques-et-de-developpement-bnetd-domain-security.yml
summary_line: DMARC
tags:
- Company
- Research
- Engineering
- Technology
---
