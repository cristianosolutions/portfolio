# Revisão do portfólio — 15/12/2026

## Verificações após a publicação

- Página inicial publicada: HTTP 200.
- Imagem Open Graph/Twitter `assets/compartilhamento.jpg`: HTTP 200; arquivo 1200 x 630.
- Currículo `assets/cristiano-magno.pdf`: HTTP 200.
- HTML publicado contém o título acessível da seção de contato e os metadados que apontam para a imagem social.
- Sitemap, robots.txt e links dos três repositórios de projetos responderam com HTTP 200 na revisão.
- O site é estático e não mantém dependências npm sem uso.
- As traduções de português do Brasil, inglês e espanhol cobrem todas as chaves marcadas no HTML; os scripts passaram na verificação de sintaxe.

## Alterações desta revisão

- Restaurada a imagem social usada pelos metadados, que estava ausente da pasta `assets` e retornava 404.
- Seção de contato associada a um título visível para dar contexto a visitantes e tecnologias assistivas.
- Bandeiras 🇧🇷 🇺🇸 🇪🇸 ao lado do tema; português do Brasil é o padrão e a última escolha fica salva no navegador.
- Removidas as dependências npm de Analytics, que não eram importadas; a integração em `analytics.js` continua carregando o script da Vercel.
- Atualizados `LEIA-ME.txt` e este relatório para descrever a publicação atual na Vercel.

## Limites desta verificação

- Esta revisão conferiu o código e os principais endereços publicados por HTTP; o posicionamento do novo seletor ainda não foi conferido em capturas de tela em vários tamanhos.
- Não foram executados novamente axe, Lighthouse, testes em leitores de tela, Safari, Firefox ou aparelhos físicos.
- O formulário usa `mailto`: o visitante ainda precisa concluir o envio no próprio aplicativo de e-mail.
- A coleta de Analytics deve ser confirmada no painel da Vercel.

## Histórico de testes anteriores — outubro de 2026

Relatórios anteriores registraram verificações de navegação, tema, menu móvel, teclado, zoom de 200%, movimento reduzido, imagens, PDF e formulário, incluindo combinações de larguras e temas e auditoria axe sem violações nos critérios testados. Esses resultados são históricos e não substituem a verificação da versão atual em navegadores e dispositivos reais.
