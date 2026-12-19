# Escudo

Site pessoal (GitHub Pages) que gera um perfil `.mobileconfig` para o iPhone do Ivo.
Endereço: https://ivopires77.github.io/escudo/

## Objetivo
Uso pessoal: ajudar o Ivo contra pornografia. O site tem o filtro, um plano em 6 passos (salvo no aparelho), guia de apps-gatilho, dicas para a hora do impulso e um contador de dias. Tom de apoio, sem julgamento.

## O que o perfil faz hoje (versão 9)
- Só filtro de DNS contra sites adultos (`com.apple.dnsSettings.managed`, DoH). Não tem mais payload de restrições.
- **Discreto:** nada no iPhone pode revelar o objetivo. O perfil aparece só como "Configuração de DNS" (sem organização, payload "DNS", arquivo `DNS.mobileconfig`). Não usar "Escudo", "pornografia" ou "adulto" em nada que vá para o iPhone.
- Padrão: NextDNS (ID da conta do Ivo, DoH `https://apple.dns.nextdns.io/<id>`; bloqueia pornografia + X via Parental Control). Opções: CleanBrowsing Família, Cloudflare Família e AdGuard Família.
- O iPhone usa um só filtro de DNS por vez: não dá para somar dois perfis de DNS.
- **Nenhum app é bloqueado.** Classificação por idade bloqueou o app do Claude, por isso foi removida.

## Limites já testados no iPhone do Ivo (não supervisionado)
- Senha de remoção (`com.apple.profileRemovalPassword`) é ignorada: o perfil é removido sem senha.
- `blockedAppBundleIDs` só funciona em aparelho supervisionado.
- O código do Tempo de Uso não impede apagar o perfil. Segunda camada no guia: Tempo de Uso › Limitar Sites Adultos (vale no Safari mesmo sem o perfil) + Instalar Apps: Não Permitir (barra apps de VPN).
- Bloquear só o X: guia na página (NextDNS com denylist + Tempo de Uso "Instalar Apps: Não Permitir").
- Na instalação o iPhone pede Face ID / código do aparelho, não o do Tempo de Uso.

## Estrutura
- `index.html`: página inteira (HTML, CSS e JS num arquivo). Gera o XML do perfil no navegador e baixa via Blob.
- `manifest.json`, `icon-180.png`, `icon-512.png`: app na Tela de Início.

## Como lançar uma versão nova do perfil
1. Em `index.html`, some 1 em `const VERSION`.
2. Adicione a novidade no topo de `const NEWS` (`{v, d, t}`).
3. Commit e push na `main`. Quem abrir o site vê a faixa amarela "Perfil novo disponível".

## Preferências
- Textos em português do Brasil, curtos e diretos.
- Manter o `PayloadIdentifier` base `br.escudo.pessoal` para o perfil novo substituir o antigo.
