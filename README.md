# Certa Backup — instaladores e atualizações

Arquivos compilados do agente Certa Backup. O código fica em repositório privado.

- **CertaBackup-Setup.exe**: instalador para Windows (interativo ou `/silencioso`). Sem o código de instalação ou a chave de implantação, fornecidos pela Certa Soluções, o agente não se liga a nenhum painel.
- **manifesto.json** + **manifesto.json.sig**: usados pela atualização automática. O agente só aceita manifestos assinados com a chave da Certa Soluções e confere o SHA-256 de cada arquivo.

Powered by Certa Soluções.
