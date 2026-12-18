# Segurança

## Resultado dos scanners

| Scanner | Resultado |
|---|---|
| Scanner Web3 da Bitget | 0 elementos de risco, 2 avisos |
| Blockaid (MetaMask) | Suspicious |

## O que o contrato não tem

- Sem função de mint — supply fixa em 27.500.000.000
- Sem blacklist e sem pause
- Sem taxa de transferência
- Sem proxy e sem upgrade
- Sem chamada externa, sem oráculo

## Funções do owner

| Função | Efeito |
|---|---|
| `updateMetadata` | troca só a string de metadados |
| `transferOwnership` | passa a posse |
| `renounceOwnership` | abandona a posse, irreversível |

O owner **não** consegue criar token, bloquear carteira nem congelar transferência. É por isso que o Blockaid marca como Suspicious: ele sinaliza qualquer função exclusiva do dono, mesmo sem poder de mint.

## Avisos abertos e mitigação

| Aviso | Causa | Como cai |
|---|---|---|
| low locked liquidity | ~100 USDT no par | aumentar e travar a liquidez |
| concentrated supply | supply concentrada em poucas carteiras | distribuir |
| ownership not renounced | owner ativo | renunciar no fim do processo |

## Histórico

O contrato anterior `0x84ca0aBE3C3c379Be38fea2C82AD4689228a2B64` tinha mint e whitelist e era marcado como Malicious pelo Blockaid. Foi substituído por este, que é burn-only.
