# Segurança e privacidade para sites

Aplique segurança proporcional ao projeto e ao risco. Um site estático também pode apresentar riscos por dependências vulneráveis, scripts de terceiros, links maliciosos, configurações incorretas ou exposição de informações.

## Regras fundamentais
- Não exponha tokens, senhas, chaves privadas ou credenciais no frontend ou no repositório.
- Não colete dados pessoais sem finalidade clara.
- Colete apenas os dados necessários.
- Use HTTPS na publicação.
- Valide dados no servidor sempre que houver backend; validação apenas no navegador não é proteção suficiente.
- Trate conteúdo externo como não confiável.
- Evite inserir HTML fornecido por usuários sem sanitização apropriada.
- Proteja endpoints, autenticação e autorização quando existirem.
- Não registre senhas, tokens ou dados pessoais desnecessários em logs.
- Mantenha dependências atualizadas e avalie alertas de vulnerabilidade.
- Configure CORS, cookies e cabeçalhos de segurança de acordo com a arquitetura real.
- Não invente conformidade com LGPD ou certificações.

## Formulários e integrações
Identifique onde os dados são enviados, quem os recebe, como são armazenados e por quanto tempo. Não crie formulário visual que aparenta enviar dados sem integração funcional.

## Terceiros
Avalie necessidade, origem e impacto de fontes, analytics, mapas, vídeos, pixels e widgets externos. Considere privacidade, desempenho e consentimento aplicável.

## Escopo da auditoria
Registre o que foi analisado, ferramentas utilizadas, limitações e riscos remanescentes. Uma revisão estática não equivale a um teste de invasão.
