---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adv-online.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 10:57:17 2027 GMT
  host: www.adv-online.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AdV (Working Committee of the Surveying Authorities of the Laender of the Federal Republic of Germany) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AdV (Working Committee of the Surveying Authorities of the Laender of the Federal Republic of Germany), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AdV (Working Committee of the Surveying Authorities of the Laender of the Federal Republic of Germany)
provider_slug: adv-working-committee-of-the-surveying-authorities-of-the-laender-of-the-federal-republic-of-germany
slug: adv-working-committee-of-the-surveying-authorities-of-the-laender-of-the-federal-republic-of-germany-domain-security
source_filename: adv-working-committee-of-the-surveying-authorities-of-the-laender-of-the-federal-republic-of-germany-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adv-online.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 10:57:17 2027 GMT\n  hsts: false\ndomains:\n- domain: adv-online.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adv-working-committee-of-the-surveying-authorities-of-the-laender-of-the-federal-republic-of-germany/security/adv-working-committee-of-the-surveying-authorities-of-the-laender-of-the-federal-republic-of-germany-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Surveying
- Geodesy
- Germany
- Public Sector
---
