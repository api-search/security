---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: opentripplanner.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 10:19:52 2027 GMT
  host: www.opentripplanner.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 11:08:49 2027 GMT
  host: docs.opentripplanner.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenTripPlanner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenTripPlanner, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: OpenTripPlanner
provider_slug: opentripplanner
slug: opentripplanner-domain-security
source_filename: opentripplanner-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opentripplanner.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:19:52 2027 GMT\n  hsts: false\n- host: docs.opentripplanner.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 11:08:49 2027 GMT\n  hsts: false\ndomains:\n- domain: opentripplanner.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opentripplanner/security/opentripplanner-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Open Source
- Transportation
- Routing
- Multi-Modal
- Community
---
