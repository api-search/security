---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "acme.trust.telia.com"
  - 0 issue "trust.telia.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nls.fi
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
- cert_expires: Mar 19 11:10:23 2027 GMT
  host: www.nls.fi
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: National Land Survey of Finland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Land Survey of Finland, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: National Land Survey of Finland
provider_slug: national-land-survey-of-finland
slug: national-land-survey-of-finland-domain-security
source_filename: national-land-survey-of-finland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nls.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 19 11:10:23 2027 GMT\n  hsts: false\ndomains:\n- domain: nls.fi\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"acme.trust.telia.com\"\n  - 0 issue \"trust.telia.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-land-survey-of-finland/security/national-land-survey-of-finland-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Geospatial Data
- Maps
- Property Register
- e-Services
- Research
---
