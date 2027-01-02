---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: genecast.com.cn
  spf: true
hosts:
- cert_expires: Mar  8 08:32:11 2027 GMT
  host: www.genecast.com.cn
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Genecast Com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genecast Com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Genecast Com
provider_slug: genecast-com
slug: genecast-com-domain-security
source_filename: genecast-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.genecast.com.cn\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:32:11 2027 GMT\n  hsts: false\ndomains:\n- domain: genecast.com.cn\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genecast-com/security/genecast-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Bioinformatics
- Genomics
- Healthcare
- Data Analytics
---
