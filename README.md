# ducast.github.io

Raiz do GitHub Pages de ducast. Só serve `/.well-known/assetlinks.json`, que diz ao Android que os links
`https://ducast.github.io/public/boardie/sala...` abrem o app BoarDie (`io.github.ducast.boardie`) direto.

`sha256_cert_fingerprints`: a chave de upload (APK instalado pelo cabo) e a chave de assinatura da Play
(Play Console › Integridade do app › Assinatura de apps › Certificado da chave de assinatura do app, SHA-256).
`.nojekyll` é necessário para o Pages servir a pasta `.well-known`.
