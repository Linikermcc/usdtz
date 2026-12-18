# Status técnico

Documento de acompanhamento. Atualizar a cada etapa concluída.

## Contratos

| Papel | Endereço | Estado |
|---|---|---|
| Atual | `0x495aa3581CD27B510f1B3104F20eDeb3fb7B0F4A` | ativo, verificado (Similar Match) |
| Legado | `0x84ca0aBE3C3c379Be38fea2C82AD4689228a2B64` | ativo, não usar em submissões |

O contrato legado foi substituído porque tinha mint e whitelist, e o Blockaid o classificava como Malicious. O atual é BurnableTeamToken: supply fixa, sem mint, sem whitelist, sem taxa.

## Liquidez

- Par atual: `0x67410bB69Cf641e5BfF431DA2d32fECEc2271C96` — ~100 USDT / 100 USDT.z
- Par legado: `0x58cc3A215DE8EC3Ad47fB706987E88fBd0017528` — ~96 USDT / 96 USDT.z, a migrar

## Feito

- Deploy via Team Finance, verificação Similar Match, pool criada, whitelist do par
- Distribuição para 3 carteiras, transferências de teste
- Landing page publicada, submissão Bitget, listagem DexScreener
- Submissão de token info na BscScan (em análise)
- PR de logo no repositório trustwallet/assets (em andamento)

## Pendente

- Migrar liquidez do par legado para o atual
- Espalhar supply entre mais carteiras
- Perfil no DexScreener (login por X ou Discord)
- Pedido na CoinMarketCap
- Renúncia de ownership (só no fim, é irreversível)
- Lock de liquidez via Mudra

## Avisos de scanner conhecidos

- `low locked liquidity` — cai com o aumento e o lock da liquidez
- `concentrated supply` — cai com a distribuição
- `ownership not renounced` — cai com a renúncia
- Blockaid marca como Suspicious por causa do owner; o contrato legado era pior (Malicious)

## Regras

- Não alterar nome, símbolo, decimais nem modo de transferência durante análise em exchange
- Sempre o contrato atual nas submissões, nunca o legado
- Toda alteração de liquidez é feita pela carteira B
