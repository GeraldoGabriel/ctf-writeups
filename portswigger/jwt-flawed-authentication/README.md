# JWT Authentication Bypass via Flawed Signature Verification

**Plataforma:** PortSwigger Web Security Academy  
**Categoria:** Autenticação / JWT  
**Dificuldade:** Practitioner (ou Apprentice, confere no lab)

## Objetivo
Explorar uma falha na verificação de assinatura de tokens JWT para obter acesso ao painel de administração e excluir o usuário `carlos`.

## Contexto
Ao fazer login com as credenciais fornecidas (`wiener:peter`), o servidor emite um token JWT assinado, armazenado pelo cliente no cookie `session`. O token contém o claim de usuário (`sub`) e é usado para autorizar requisições.

## Reconhecimento
- Login com `wiener:peter` → cookie `session` contém um JWT.
- Decodificação do token (base64url) revela o payload com o claim `sub: wiener`.
- A extensão JWT do Burp Suite foi usada para inspecionar e modificar o token.

## Exploração
1. Interceptei a requisição autenticada e alterei o cabeçalho do JWT para `alg: none`, removendo a assinatura.
2. Reenviei a requisição. O servidor aceitou o token sem assinatura — confirmando que não valida o algoritmo nem exige assinatura.
3. Com a mesma extensão, alterei o claim `sub` para `administrator` (tentando `admin` primeiro, depois `administrator`).
4. A resposta confirmou acesso como administrador. Alterei o cookie `session` diretamente no storage do navegador e acessei o painel admin.
5. No painel, excluí o usuário `carlos`.

## Por que funcionou
O servidor confiava no cabeçalho `alg` enviado pelo cliente e não exigia uma assinatura válida. Ao aceitar `alg: none`, qualquer payload modificado (incluindo `sub: administrator`) era aceito como autêntico.

## Mitigação
- Rejeitar explicitamente o algoritmo `none`.
- Validar a assinatura com uma chave secreta forte e algoritmo seguro (ex: RS256/HS256 com segredo robusto).
- Nunca confiar em claims do cliente sem verificação criptográfica.
- Usar bibliotecas JWT atualizadas e configuradas para não aceitar algoritmos não seguros.

## Aprendizado
JWT é codificação + assinatura, não criptografia. A integridade do token depende inteiramente de o servidor validar a assinatura e o algoritmo. Aceitar `alg: none` é equivalente a confiar em qualquer payload enviado pelo cliente.
