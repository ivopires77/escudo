# Escudo

Site pessoal (GitHub Pages) que gera um perfil `.mobileconfig` para o iPhone do Ivo.
Endereço: https://ivopires77.github.io/escudo/

## O que o perfil faz hoje (versão 6)
- Só filtro de DNS contra sites adultos (`com.apple.dnsSettings.managed`, DoH).
- Padrão: CleanBrowsing Família. Opções: Cloudflare Família e AdGuard Família.
- **Nenhum app é bloqueado.** Classificação por idade bloqueou o app do Claude, por isso foi removida.
- O payload de restrições (`com.apple.applicationaccess`) só entra se alguma "regra extra" for ligada.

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
