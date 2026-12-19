# Carteira Estudante — Campus Aurora

Protótipo educacional responsivo para competição, com instituição e perfis fictícios. Todas as telas indicam **DEMONSTRAÇÃO — SEM VALIDADE**. Sem relação com instituições reais. O cartão não comprova matrícula nem direito a meia-entrada.

## Executar

Não exige dependências ou etapa de build. Nesta pasta, execute `python3 -m http.server 8080` e acesse http://localhost:8080.

## Acessos públicos de teste

| Usuário | Senha | Perfil |
| --- | --- | --- |
| Nivian | nivian | Psicologia · DEMO-001 |
| Nice | nice | Biomedicina · DEMO-002 |

Os acessos são simulados no navegador e estão no código público: **não oferecem autenticação segura e não devem proteger dados reais**. Somente o nome de usuário pode ser lembrado no localStorage. A senha não é gravada. A sessão de demonstração usa sessionStorage.

## Telas e comportamento

Login com exibição da senha e validação, início, menu lateral acessível, troca de perfil, cartão fictício, compartilhamento e avisos das áreas simuladas. O campo de código é explicitamente demonstrativo e não valida documentos. Não usa CPF, RG, nascimento ou endereço reais.

## Celulares

Layout responsivo para navegadores atuais no Android e iPhone/iOS. Pode ser adicionado à tela inicial pelo menu do navegador. Não é aplicativo nativo nem oferece uso offline garantido. Fontes, ilustrações SVG e demais recursos são locais, sem rastreadores ou serviços externos.

## Vercel

Importe o repositório, selecione `Carteira Estudante` como Root Directory, framework Other, sem comando de build e sem instalação. A publicação entrega HTML, CSS e JavaScript estáticos.
