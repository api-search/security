---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: true
  domain: go.jp
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 24 10:00:19 2027 GMT
  host: www.ipa.go.jp
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Digital Architecture Design Center(DADC), Information-technology Promotion Agency (IPA) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digital Architecture Design Center(DADC), Information-technology Promotion Agency (IPA), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Digital Architecture Design Center(DADC), Information-technology Promotion Agency (IPA)
provider_slug: digital-architecture-design-center-dadc-information-technology-promotion-agency-ipa
slug: digital-architecture-design-center-dadc-information-technology-promotion-agency-ipa-domain-security
source_filename: digital-architecture-design-center-dadc-information-technology-promotion-agency-ipa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ipa.go.jp\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 10:00:19 2027 GMT\n  hsts: false\ndomains:\n- domain: go.jp\n  dnssec: false\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digital-architecture-design-center-dadc-information-technology-promotion-agency-ipa/security/digital-architecture-design-center-dadc-information-technology-promotion-agency-ipa-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Government
- IT Innovation
- Standards
- Research
---
