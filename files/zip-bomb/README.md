# Zip bomb

Uma *zip bomb* (bomba de descompressão) é um arquivo compactado que, ao ser extraído, produz um volume de dados muito maior que o tamanho original. Essa expansão pode esgotar o espaço em disco e consumir CPU ou memória. O mesmo efeito pode ocorrer em outros formatos de compressão, como XZ.

| Arquivo | Tamanho após descompressão |
| --- | ---: |
| [demo_1GB.zip](demo_1GB.zip) | 1 GiB |
| [demo_50GB.zip](demo_50GB.zip) | 50 GiB |
| [demo_50GB.xz](demo_50GB.xz) | 50 GiB |
| [demo_500GB.xz](demo_500GB.xz) | 500 GiB |

Os tamanhos da tabela vêm dos metadados dos arquivos. Se precisar extrair uma amostra, use um ambiente de teste com limites de recursos.

David Fifield demonstra como uma bomba ZIP pode se expandir por completo em uma única etapa de descompressão. [A better zip bomb — USENIX WOOT ’19](https://www.usenix.org/conference/woot19/presentation/fifield).
