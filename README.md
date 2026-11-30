# Central de automações

Infraestrutura pública de validação e automação. Nenhum código privado, segredo, dado de produção ou log privado deve ser publicado aqui.

## Estado

- Teste inicial de execução sem acesso a produção.
- Publicação em produção desabilitada até homologação das permissões, controles e recuperação.

## Conexão restrita (etapa de homologação)

O workflow `Restricted SSH connection probe` usa somente uma chave exclusiva de teste com comando fixo no servidor, sem shell, encaminhamentos, leitura de dados ou alteração de arquivos da aplicação. Executado apenas na main, via marcador `.github/operations/ssh-probe.txt` ou execução manual. Secrets exclusivamente no ambiente production. Nenhuma saída privada é publicada. O teste não concede acesso de deploy. A operação de publicação necessita de um controlador separado, limites explícitos e homologação de recuperação; não reutilizar credencial SSH irrestrita nesta central pública.
