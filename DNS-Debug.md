DNS Debug

| TYPE | NAME         | Content
|------|--------------|-------------------------------------------------|
| TXT  | example.com  | v=spf1 -all                                     |
| TXT  | *._domainkey | v=DKIM1; p=                                     |
| TXT  | _dmarc       | v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s; |