# Registro de verificação

## Contrato

- Endereço: `0x495aa3581CD27B510f1B3104F20eDeb3fb7B0F4A`
- Rede: BNB Smart Chain (chain id 56)
- Verificado em: 2026-12-16
- Tipo de verificação: **Similar Match**

## Parâmetros de compilação

| Campo | Valor |
|---|---|
| Contract name | BurnableTeamToken |
| Compiler | v0.6.12+commit.27d51765 |
| Optimization | Yes, 200 runs |
| evmVersion | default |
| License | MIT |
| Swarm hash | ipfs://090174b5d919d594973399bd074c0792a8b1f6c6ec25cd69e6f7443127495cbb |

## Similar Match

Bytecode idêntico ao contrato já verificado `0x6b1f7746d9574ee74b094f023d9cec40705c21a2`. O bytecode foi publicado pela ferramenta oficial da Team Finance, que compila com os parâmetros acima; por isso a BscScan reconhece a correspondência sem recompilação manual.

Conferência: https://bscscan.com/contractdiffchecker?a1=0x495aa3581CD27B510f1B3104F20eDeb3fb7B0F4A

## Construtor

constructor(
string name,
string symbol,
uint8 decimals,
uint256 supply,
address owner,
address feeWallet,
string metadata_ipfs_hash
)


Argumentos efetivamente usados:

| # | Parâmetro | Valor |
|---|---|---|
| 1 | name | `Tether USD Bridged ZED20` |
| 2 | symbol | `USDT.z` |
| 3 | decimals | `18` |
| 4 | supply | `27500000000000000000000000000` (27,5 bilhões com 18 casas) |
| 5 | owner | `0x64194cb0Ab428a6242B5cDFf47DeCC78cbc4597A` |
| 6 | feeWallet | carteira de taxa da Team Finance, fornecida pela ferramenta |
| 7 | metadata_ipfs_hash | vazio |

## 7. Superfície do contrato

Funções públicas:

`name`, `symbol`, `decimals`, `totalSupply`, `balanceOf`, `transfer`, `transferFrom`, `allowance`, `approve`, `increaseAllowance`, `decreaseAllowance`, `burn`, `burnFrom`, `owner`, `transferOwnership`, `renounceOwnership`, `updateMetadata`, `metadata`, `metadata_ipfs_hash`.

Funções exclusivas do owner: `updateMetadata`, `transferOwnership`, `renounceOwnership`.

Não existem: `mint`, `pause`, `blacklist`, `setTax`, proxy, delegatecall, chamada externa.

## 8. Eventos

`Transfer`, `Approval`, `OwnershipTransferred`, `MetadataUpdated`, `TeamFinanceTokenMint` (emitido uma única vez, na criação, apesar do nome).

## 9. Como reconferir

1. Abra a aba Contract do endereço e confirme o selo Similar Match e o nome `BurnableTeamToken`
2. Confirme o compilador `v0.6.12` e a otimização em 200 runs
3. Abra o contrato de referência `0x6b1f7746...` e compare os bytecodes na ferramenta de comparação
4. Na aba Read, consulte `totalSupply`, `decimals`, `owner` e confirme que batem com a seção 6
5. Na aba Read, confirme que não existe `mint` — o supply não pode subir

## 10. O que não está coberto

- Não há auditoria manual de terceiros publicada
- Não há teste unitário no repositório
- A verificação atesta correspondência de bytecode, não qualidade de código

## 11. ABI

Disponível em `contract/abi.json`.
