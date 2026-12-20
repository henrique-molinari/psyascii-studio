# Política de Segurança

## Versões suportadas

Apenas a versão publicada em <https://psyascii.guaxim.com/> (ramo `main`) recebe correções de segurança.

## Como reportar uma vulnerabilidade

**Não abra uma issue pública** para falhas de segurança.

Use o relatório privado do GitHub: aba **Security** do repositório → **Report a vulnerability**
(<https://github.com/henrique-molinari/psyascii-studio/security/advisories/new>).

Inclua, se possível:

- descrição do problema e do impacto;
- passos para reproduzir (navegador, versão, arquivo de teste);
- sugestão de correção, se houver.

## O que esperar

- Confirmação de recebimento em até **7 dias**.
- Avaliação e plano de correção em até **30 dias**, conforme a gravidade.
- Crédito ao pesquisador na correção, se desejado.

Pedimos divulgação coordenada: não publique detalhes antes da correção.

## Escopo

O projeto roda 100% no navegador, sem backend, analytics ou CDN, e nenhuma imagem sai do dispositivo do usuário. São relevantes, por exemplo:

- XSS no charset personalizado ou no HTML exportado;
- falhas na validação de tipo e tamanho de arquivos;
- vazamento de dados para fora do navegador;
- problemas na leitura de receitas por link (`#r=`).

Fora de escopo: ataques que exigem acesso físico ao dispositivo, falhas em navegadores e engenharia social.
