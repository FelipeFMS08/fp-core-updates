# FP Core — canal de atualização (assinado)

Feed HTTPS público do atualizador do FP Core (Ed25519, chave pública embutida no app).

- `latest.json` — manifesto assinado (`fp-core-update-v1`)
- `fp-core_0.1.26_x64-setup.exe` — instalador
- `SHA256SUMS.txt` — hashes do instalador e do manifesto
- `config.example.json` — `feed_url`: `https://felipefms08.github.io/fp-core-updates/`

O app busca `https://felipefms08.github.io/fp-core-updates/latest.json`. A chave privada de assinatura NÃO está aqui nem no controle de versão.
