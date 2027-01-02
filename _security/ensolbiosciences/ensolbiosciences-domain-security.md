---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ensolbio.co.kr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 21 02:26:22 2027 GMT
  host: ensolbio.co.kr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ensolbiosciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ensolbiosciences, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ensolbiosciences
provider_slug: ensolbiosciences
slug: ensolbiosciences-domain-security
source_filename: ensolbiosciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ensolbio.co.kr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 02:26:22 2027 GMT\n  hsts: false\ndomains:\n- domain: ensolbio.co.kr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ensolbiosciences/security/ensolbiosciences-domain-security.yml
summary_line: TLSv1.3
tags:
- Biotechnology
- Drug Discovery
- Peptide Synthesis
- Bioinformatics
- Clinical Trials
---
