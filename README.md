# PCPI-Appli-Clone

Estudo, documentação e melhorias do **Appli-Clone**: o clone de 20 MHz da **PCPI Appli-Card**, placa co-processadora Z80 que roda CP/M no Apple II (II+, IIe, IIgs). Este clone se baseia na placa "Z80 card" v2.1 de **Alex Freed** (2008).

Projeto do **Tabajara Labs** ([tabalabs.com.br](https://tabalabs.com.br)). O repositório é atualizado a cada mudança no projeto.

## A placa em uma frase

É um computador Z80 completo (Z84C0020 a 20 MHz, EPROM de boot e SRAM de 128K ou 512K com bancos) que conversa com o Apple por duas "caixas de correio" de 1 byte (2 × 74HCT574). Toda a lógica de interface fica num CPLD **XC9536XL**. O Apple faz vídeo, teclado e disco; o Z80 roda o CP/M.

## O que tem aqui

| Pasta | Conteúdo |
|---|---|
| [`docs/`](docs) | **Proposta da placa nova (v3)** (`proposta_placa_nova_v1.pdf`). **Análise** da ROM, da BIOS e do CPLD da placa atual, com propostas de melhoria (`Appli-Card_analise_v2.pdf`/`.md`). **Relatório do levantamento do esquema** a partir dos gerbers (`levantamento_v1.pdf`). Fonte HTML dos PDFs em `fontes/`; versões antigas em `arquivo/` |
| [`hardware/kicad/`](hardware/kicad) | **Esquema reconstruído do cobre** (KiCad 7): `.kicad_pro`/`.kicad_sch`, PDF e netlist em CSV. A netlist do KiCad foi conferida contra a do cobre: 70 de 70 nets |
| [`hardware/freed-original/`](hardware/freed-original) | Material original: gerbers `z80_2_1`, esquemas de 2009 e de 2017 ("with updates"), BOM, notas de montagem e fotos |
| [`cpld/`](cpld) | `pcpi_intf.v` (Verilog do Alex Freed, rev 2.1), o JED do XC9536XL usado nas placas e, em `2009-original/`, os fontes de 2009 e a GAL da expansão USB (`pcpi.abl`) |
| [`rom/`](rom) | ROM de boot Z80 da PCPI (2K, imagem de 27256 e de 27512) |
| [`software/desmontagens/`](software/desmontagens) | Desmontagens comentadas: ROM de boot Z80, BIOS CP/M (F200h–FFFFh), host 6502 residente no Apple ($B000) e o servidor Z80 do RAM disk do DOS 3.3 |
| [`software/apple/`](software/apple) | Teste em Applesoft (reset, ID, leitura da EPROM, execução de código Z80, troca de bancos) e um carregador 6502 de 62 bytes que puxa código da EPROM do Z80 |
| [`discos/`](discos) | Imagens `.po` dos discos StarCard (PCPI) e PCPI-ProDOS (Steven Hirsch), mais os arquivos extraídos de cada disco |
| [`manuais/`](manuais) | Manual OEM da PCPI (PDF escaneado e OCR em texto), mini-manual de John D. Baker e o projeto SIO (serial de alta velocidade) de Klein e Baker |

## Placa nova (v3), em estudo

A proposta em [`docs/proposta_placa_nova_v1.pdf`](docs/proposta_placa_nova_v1.pdf) mantém a compatibilidade total com o software PCPI e acrescenta:

- ROM de slot no Apple, com boot sem disquete (`PR#n`);
- modo Slinky/RamFactor: a RAM da placa vira RAM disk nativo do ProDOS e memória para o AppleWorks;
- SRAM de 12 ns (até 1 MB) e flash gravável na placa;
- dois EPM7128S com JTAG e handshake por hardware (/WAIT e RDY);
- microSD ligado direto no Z80, RTC com tick de interrupção e UART/USB opcional.

## Principais achados (placa atual)

- **A SRAM de 512K já tem software.** O `RDSK512.DVR` (Hirsch) cria um RAM disk de 392K no CP/M, e o `DOSRDSK` (StarCard) cria um RAM disk no DOS 3.3. Falta um RAM disk para ProDOS.
- **O gargalo não é o Z80**, é o handshake do 6502: 21 ciclos por byte, uns 48 KB/s. Lendo em rajada, sem consultar o status a cada byte, dá para chegar a uns 125 KB/s só com software.
- **Oscilador:** um R3 de 5K6 em série com o ressonador a 20 MHz explica bem por que "só alguns 74HC00 funcionam".
- **O CPLD não grava pelo JTAG na placa**, porque TDI, TMS e TCK estão presos a 3,3 V.
- **/WAIT e /BUSRQ do Z80** estão ligados direto em +5 V.
- **A ROM de boot fica só no barramento do Z80.** U4 e U11 (não montados) são a expansão USB FT245 + GAL, também no lado do Z80.
- **Com SRAM de 128K**, os bancos 2, 3, 6 e 7 ficam sem memória.

Os detalhes estão em [`docs/`](docs).

## Convenções

- Os arquivos gerados neste projeto levam versão no nome (`_v1`, `_v2`, …). Em cada pasta fica só a versão corrente; as anteriores vão para um subdiretório `arquivo/`.
- Textos em português.

## Créditos e direitos

- **PCPI (Personal Computer Products, Inc.)**: Appli-Card original, ROM de boot, CP/M e manual OEM (ROM com créditos a Winthrop L. Saville III e Raymond Klein).
- **Alex Freed**: placa Z80 v2.1 (gerbers, esquemas e Verilog do CPLD).
- **Steven N. Hirsch**: PCPI-ProDOS e drivers (`RDSK512.DVR` e outros).
- **John D. Baker**: mini-manual da Appli-Card; com Raymond Klein, o projeto SIO.
- **MicroPro**: StarCard e utilitários.

O material de terceiros é reproduzido para fins de preservação e estudo e continua pertencendo aos seus autores. Se você é titular de algum desses direitos e quer que algo seja retirado, abra uma *issue*.

O trabalho próprio do Tabajara Labs está em `docs/`, `hardware/kicad/`, `software/apple/` e nas desmontagens comentadas.

## Licença

Conteúdo original sob **CC BY‑NC 4.0**: uso livre, inclusive em outros projetos, **desde que citada a origem (Tabajara Labs)** e **sem fins comerciais**. Detalhes em [`LICENCA.md`](LICENCA.md); texto legal em `LICENSE`. Material de terceiros mantém as licenças originais.
