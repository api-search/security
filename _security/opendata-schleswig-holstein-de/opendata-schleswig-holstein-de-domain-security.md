---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:dataportpki@dataport.de"
  - 0 issue "godaddy.com"
  - 0 issue "d-trust.net"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: schleswig-holstein.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: opendata.schleswig-holstein.de
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Open Data Schleswig-Holstein Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Data Schleswig-Holstein, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Open Data Schleswig-Holstein
provider_slug: opendata-schleswig-holstein-de
slug: opendata-schleswig-holstein-de-domain-security
source_filename: opendata-schleswig-holstein-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opendata.schleswig-holstein.de\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: schleswig-holstein.de\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:dataportpki@dataport.de\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"d-trust.net\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opendata-schleswig-holstein-de/security/opendata-schleswig-holstein-de-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Open Data
- CKAN
- Data Catalog
- DCAT
- Government Data
- State Government
- Germany
---
