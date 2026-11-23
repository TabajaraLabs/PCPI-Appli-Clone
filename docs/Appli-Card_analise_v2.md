# Appli-Clone (Freed Z80 / clone da PCPI Appli-Card): análise da ROM, da BIOS e do CPLD, com propostas de melhoria

*Versão 2, 21/11/2026 (v1 de 18/11 + correções do levantamento do cobre, ver §0). Fontes analisadas: `E:\Dropbox\Area de Trabalho\eagle\Apple\Appli-Clone` (esquemas 2009 e 2017, `pcpi_intf.v`, `pcpi.abl`, `9536xl appli clone.JED`, `programa appli-card*.BIN`, BOM, instruções), `E:\Arvore do Conhecimento\Appli-Card` (manual OEM da PCPI, com OCR feito aqui, e o mini-manual) e `E:\Arvore do Conhecimento\Discos Appli-card` (discos StarCard 1 e 2 e PCPI-ProDOS de Steven Hirsch). Desmontei a ROM Z80, a BIOS CP/M (`STARCPM`), o "host" 6502 que roda no Apple, os drivers `RAMDISK.DVR`/`RDSK512.DVR` e o servidor de RAM disk do `DOSRDSK`. As listagens estão nesta pasta.*

---

## 0. Correções e novidades da v2 (levantamento do cobre, 21/11/2026)

O esquema foi reconstruído a partir dos gerbers (`appli_clone_v1.kicad_sch`, `appli_clone_esquema_v1.pdf`, `levantamento_v1.pdf`). Isso corrige ou completa a v1 nestes pontos:

- **/WAIT e /BUSRQ do Z80 vão direto a +5 V.** O R7 é pull-up só do /INT. Para usar o /WAIT, é preciso cortar a trilha.
- **JTAG do CPLD:** TDI, TMS e TCK estão presos a 3,3 V e o TDO está solto. O CPLD **não pode ser gravado na placa**, só fora dela.
- **Oscilador:** o R3 (5K6) fica em série entre o inversor e o ressonador, o que forma um passa-baixas de ~1,3 MHz com os 22 pF. É uma causa provável de só alguns 74HC00 oscilarem. Teste: R3 de 220–470 Ω.
- **SRAM de 128K** (a placa da foto usa uma K6T1008C2C): bancos 2, 3, 6 e 7 vazios, 4 e 5 repetem 0 e 1. O `RDSK512.DVR` só serve com a AS6C4008 de 512K.
- **Slot:** INT IN/OUT e DMA IN/OUT não são repassados (cadeia de prioridade interrompida); A3–A15, IOSTROBE e RDY não chegam ao cobre.
- **U4 e U11 ficam no barramento do Z80** (USB FT245 + GAL em E0h–E3h). Não servem como ROM de boot do Apple sem fios e sem regravar o CPLD (ver `levantamento_v1.pdf`, §5). O pino 12 da GAL vai ao A15 da EPROM (com R6 de pull-down).
- **BOM:** U2 aparece como "not used" e o CPLD não está listado; U9/U10 devem ser HCT; R8 está ausente; U7, C4, C6 e R1 não existem no cobre.

---

## 1. Resumo: o que importa

1. **A SRAM de 512K já tem uso.** O pacote PCPI-ProDOS de Steven Hirsch (disco "PCPI ProDOS Disk 2") traz o **`RDSK512.DVR`**, feito justamente para a placa do Alex Freed: ele configura os bancos 1 a 7 como RAM disk de **392K** para o CP/M (7 × 56K). E o **`DOSRDSK`** do disco StarCard 1 é um RAM disk para o **DOS 3.3**: ele detecta sozinho até 8 bancos e usa os 64K inteiros de cada um, porque roda com a área comum desligada. O que **não existe** é um RAM disk para **ProDOS**. Esse é o primeiro projeto que eu faria, e não exige mudar hardware.
2. **A velocidade do Z80 já não é o gargalo.** A 20 MHz sem wait states, o Z80 fica cerca de 3,8× mais rápido que a Appli-Card original (6 MHz, com 1 wait em M1). Tudo o que passa pelo Apple (console, disco, carga do CCP) fica preso ao laço de handshake do 6502: **21 ciclos por byte ≈ 48 KB/s**. O Z80 atende cada byte em ~2,5 µs, então o 6502 a 1 MHz pode ler **sem consultar o status** ("modo rajada"). Com o laço desenrolado, isso dá **~8 ciclos por byte ≈ 125 KB/s**, só com software.
3. **Dois problemas de robustez do hardware explicam as manias da montagem.**
   - O clock vem de um **oscilador feito com portas NAND do 74HC00** a 20 MHz. Isso está no limite do que um HC00 *com buffer* consegue, e é por isso que "só alguns SN74HC00N da TI funcionam". Um oscilador encapsulado de 20 MHz, ou um 74HCU04, resolve.
   - O **tempo de acesso da memória a 20 MHz está fora da especificação.** O /CE da RAM é gerado pelo CPLD a partir de /MREQ. No ciclo M1 sobram uns 30 ns para a RAM responder pelo /CE, e a AS6C4008-55 especifica 55 ns (a DS1245-85 do esquema original, 85 ns). Funciona porque os chips reais são mais rápidos que o datasheet, mas a margem é pequena. Isso pode ser medido com o 16702B.
4. **O CPLD (XC9536XL) está com os 34 pinos de I/O ocupados.** Sobram macrocélulas, mas não pinos. O único pino "livre" na prática é o **NMI** (compilado como constante 1 quando `HAVE_NMI` não está definido). Ele pode virar **/WAIT** ou **/INT** com um corte de trilha e um fio.
5. **Só 1.376 bytes dos 64K da EPROM têm código** (a ROM original da PCPI tem 2K). Sobram ~62K para uma "ROM 2.0" com servidor de RAM disk, comandos de bloco, monitor e até o próprio CP/M em ROM.
6. Há uma **inconsistência na BOM**: ela pede **74HC574** para U9/U10, mas as instruções (e o Alex Freed) dizem que tem que ser **HCT** ou LS, porque as entradas vêm do barramento TTL do Apple e o clock vem do CPLD a 3,3 V. Vale corrigir a BOM.

---

## 2. Como a placa funciona

### 2.1 Arquitetura

É a mesma ideia da Appli-Card da PCPI: um **computador Z80 completo** (CPU, RAM, ROM) que conversa com o Apple por **duas "caixas de correio" de 1 byte**, sem acesso à memória do Apple:

```
 Barramento Apple (6502, 1 MHz)                         Barramento Z80 (20 MHz)
  D0-D7 ──► U9 (74HCT574) "toz80" ──────────────────►  porta 20h (IN)
  D0-D7 ◄── U10 (74HCT574) "to65" ◄──────────────────  porta 00h (OUT)
  D7    ◄── CPLD (flags de status) ──── CPLD ────────►  porta 40h (D7, D0)
  DEVSEL, IOSEL, A0-A2, R/W, RESET ─► CPLD ◄─ A5-A7, A15, /IORQ, /MREQ, /RD, /WR, D0-D3, D6
                                          └─► /CE da ROM, /CE da RAM, A16-A18, /RESET do Z80
```

O 6502 escreve um byte no latch U9 e o Z80 lê. O Z80 escreve no U10 e o 6502 lê. Dois flip-flops no CPLD (`data_rdy_to80` e `data_rdy_to6502`) indicam se cada caixa está cheia. **Todo** o trabalho de I/O (vídeo, teclado, disco, impressora) é feito pelo 6502 a pedido do Z80, por um protocolo de comandos sobre essas caixas.

### 2.2 Lado do Apple (endereços $C0n0–$C0n7, n = 8 + slot)

| Endereço | Leitura | Escrita | Origem no CPLD |
|---|---|---|---|
| $C0n0 | byte vindo do Z80 (e **limpa** o flag "dado p/ 6502") | — | `cpu6502_reads_data`, `clr_z80_data` |
| $C0n1 | — | byte para o Z80 (liga "dado p/ Z80") | `wr_data_from_6502` |
| $C0n2 | D7 = 1 se o Z80 **ainda não leu** o último byte | — | `data_rdy_to80` |
| $C0n3 | D7 = 1 se **há byte** do Z80 esperando | — | `data_rdy_to6502` |
| $C0n5 | qualquer acesso **reseta o Z80** | idem | `reset` |
| $C0n6 | (no original: interrupção via CTC canal 3) — **não implementado** | | |
| $C0n7 | NMI do Z80, **só se compilado com `HAVE_NMI`** | idem | `NMI_z80` |
| $Cn00–$CnFF (IOSEL) | devolve o **mesmo latch** do $C0n0 (sem limpar o flag) | — | `cpu6502_reads_data` |

Repare na última linha: **a placa não tem ROM de slot**. A página $Cn00 só espelha o latch. Por isso não dá para dar boot no CP/M com `PR#n`: é sempre preciso um disco que carregue o código 6502.

### 2.3 Lado do Z80 (portas: só A7–A5 são decodificados, então cada porta aparece espelhada 32 vezes)

| A7 A6 A5 | Porta | Função |
|---|---|---|
| 000 | 00h | OUT: byte para o 6502 (latch U10) |
| 001 | 20h | IN: byte do 6502 (latch U9) e limpa o flag |
| 010 | 40h | IN: D7 = há byte do 6502; D0 = o 6502 ainda não leu o meu |
| 011 | 60h | OUT D0: 1 = ROM ligada em 0000–7FFF ("shadow"), 0 = RAM |
| 100 | 80h | livre (no original: CTC Z80 em 80h–83h) |
| 101 | A0h | livre |
| 110 | C0h | OUT: seleção de banco (ver abaixo) |
| 111 | E0h | reservado para a GAL opcional (USB FTDI, `pcpi.abl`: E0h dados, E2h/E3h status) |

**Registrador de banco (porta C0h)**, compatível com o "Appli-Disc RAM extender" da PCPI (confirmei pelo manual OEM, pág. de "RAM extender usage notes"):

- D3–D1 = número do banco de 64K (0–7). O original só ia até o banco 4 (256K extras).
- D6 = 0: **área comum ligada**. Os 8K de cima (E000–FFFF) sempre mostram o banco 0, seja qual for o banco selecionado. Com o jumper "8/16" cortado e R8 montado, ficam 16K (C000–FFFF).
- D6 = 1: área comum desligada, os 64K inteiros vêm do banco selecionado.
- O registrador é **só de escrita** (não dá para ler o banco atual). O reset volta para banco 0 com a área comum ligada.

O decodificador da área comum é o U6B do 74HC00 (`mem_top` = NAND(A13,A14)). Daí o comentário no Verilog de que o sinal é "ativo baixo".

**Detalhe do A17:** a saída `addr_17` é **invertida**, porque no chip de 128K esse pino é o CS2 (ativo alto). Com a AS6C4008 de 512K isso só embaralha a numeração física dos bancos, sem efeito prático. Com 128K (DS1245, 681000, K6T1008), só os bancos 0 e 1 têm RAM própria; os bancos 4 e 5 repetem o 0 e o 1, e os bancos 2, 3, 6 e 7 ficam **sem memória** (CS2 = 0). *(corrigido na v2)*

### 2.4 A ROM de boot (EPROM, 2K usados)

É a ROM original da PCPI (`Copyright (c) 1982 Personal Computer Products, Inc.`), com os créditos de Winthrop L. Saville III e Raymond Klein. Os dois `.BIN` são a mesma ROM: o de 64K só tem a imagem repetida nas duas metades (o pino 1 = A15 vai para R6/GAL). O fluxo:

1. **Reset → 0000h:** escreve `1F, 1E, … 01` nas portas DFh…C1h e por fim `00` em C0h. Em hardware de 8 bancos todas essas portas são o mesmo registrador, então **o estado final é banco 0 com área comum ligada**. Isso é importante, porque significa que **o reset não destrói os bancos 1–7**.
2. Testa a assinatura `AA55h` em FFFEh (área comum).
   - **Presente (reset "quente"):** pula todos os testes e vai direto ao laço de comandos.
   - **Ausente (power-up):** testa checksum da ROM e RAM (só do banco 0), procura o CTC em 80h/81h (não acha, segue), grava a assinatura e envia o "Z" (5Ah) para o 6502.
3. **Laço de comandos** (o 6502 manda o número do comando e os parâmetros, todos de 16 bits em little-endian):

| Cmd | Função |
|---|---|
| 0 | devolve 8 bytes de identificação (`"Z80"`, versão, nº de série) |
| 1 | **lê memória**: endereço, tamanho → bytes para o 6502 |
| 2 | **escreve memória**: endereço, tamanho, bytes |
| 3 | **chama** um endereço (é assim que o CP/M é iniciado) |
| 4 | OUT porta, valor |
| 5 | IN porta → valor |
| F0h | teste de memória comandado pelo 6502 |

4. Se o 6502 não manda nada por ~2 minutos (laço de `A0h × 65536` iterações), a ROM entra num **teste de memória sem fim** do banco 0, para burn-in. Isso também está no manual OEM.
5. **NMI (0066h)** com a ROM ligada: volta para o caminho de inicialização. Com o CP/M rodando, 0066h cai **dentro do FCB padrão (005Ch–007Fh)**, então um NMI ali seria um desastre. É por isso que o NMI está desligado no CPLD.

Os comandos 1, 2 e 4 já permitem, **com a ROM atual**, que um programa no Apple selecione um banco (cmd 4: `OUT C0h,n`) e leia ou escreva memória (cmd 1/2). Só que com a ROM ligada, a metade de baixo (0000–7FFF) é ROM, e a ROM de 2K não tem comando de bloco. Na prática, os softwares de RAM disk **enviam um servidor Z80 próprio** pelo cmd 2 e o iniciam pelo cmd 3. É o que o `DOSRDSK` faz.

### 2.5 A BIOS do CP/M (arquivo `STARCPM` / `PCPICPM`)

Layout na memória do Z80 (CP/M 2.2 de 56K efetivos):

| Endereço | Conteúdo | Banco |
|---|---|---|
| 0000–DBFF | TPA (55K) | banco 0 (ou o selecionado) |
| DC00–E3FF | CCP | **DC00–DFFF ainda é bancado!** |
| E400–F1FF | BDOS | área comum |
| F200–FFFF | BIOS, buffers, tabela de vetores IM2 em FFxx | área comum |

No disco, a imagem começa com o setor de boot 6502 (que lê as trilhas 0–2 via $C08x do Disk II) e termina com o **"host" 6502** que fica residente no Apple em **$B000**, com a tabela de saltos em $B000–$B020. O laço principal do host (em $B0C0) espera um comando do Z80 em $C0n3/$C0n0 e despacha por tabela. As rotinas de bloco são, por exemplo, $B3B6 (Z80→6502) e $B386 (6502→Z80):

```
B3BF  LDA $C083,X   ; 4  status: há byte?
      BPL B3BF      ; 2
      LDA $C080,X   ; 4  lê o byte
      STA ($05),Y   ; 6
      INY           ; 2
      BNE B3BF      ; 3   → 21 ciclos/byte ≈ 48,7 KB/s a 1,023 MHz
```

E do lado Z80 (BIOS em F7DC/F801):

```
F7E4  IN A,(40h)  ; 11T
      RRCA        ;  4T
      JR C,F7E4   ;  7T
      OUTI        ; 16T
      JR NZ,F7E4  ; 12T  → 50T = 2,5 µs/byte a 20 MHz
```

Observações sobre a BIOS:

- **Warm boot:** o CCP+BDOS (1600h bytes = 5,5K) é **recarregado a partir de uma cópia que o host 6502 guarda na memória do Apple** (a partir de $9100), byte a byte pela caixa de correio. Leva ~0,12 s, mais o trabalho do 6502. Com RAM sobrando na placa, isso poderia vir de um banco em microssegundos.
- **RAM disk bancado genérico** (F75D/F766/F77E): converte o número do setor em (banco, página) por subtrações sucessivas usando uma tabela em FB88h (quantidade de bancos, páginas por banco, código de porta de cada banco). Depois faz `DI / OUT (C0h),banco / LDIR 256 / OUT (C0h),0 / EI`. O buffer de setor fica na área comum, por isso funciona com o TPA "sumindo" durante a cópia. 256 bytes levam ~0,27 ms a 20 MHz, ou seja, o RAM disk é praticamente instantâneo.
- A BIOS liga **IM 2 com I=FFh** (pensando no CTC). Como a placa não tem CTC e o /INT está em pull-up (R7), nunca chega interrupção.
- Os drivers `.DVR` (vídeo, disquete, impressora, RAM disk) são **código 6502**, e o `INSTALL.COM` monta o arquivo `DRIVERS`, carregado no Apple no boot.

### 2.6 Quem já usa a memória extra

| Software | Disco | Uso | Capacidade na placa de 512K |
|---|---|---|---|
| `RAMDISK.DVR` (PCPI) | StarCard 2 | RAM disk CP/M para o Appli-Disc RAM extender. Tabela `02 04 06 08` (bancos 1–4), mas sai de fábrica com 0 bancos configurados | até 4 × 56K = 224K |
| **`RDSK512.DVR`** (Hirsch) | PCPI ProDOS 2 | idem, já configurado: **7 bancos (`02…0E`) × E0h páginas** | **392K** ("390K" no `READ.ME`) |
| **`DOSRDSK` / `NRDRDSK`** (MicroPro StarCard) | StarCard 1 | RAM disk para **DOS 3.3**. Testa os bancos 0, 2, …, 0Eh escrevendo FFh e o índice no endereço 0 (detecta aliasing), copia um servidor de ~234 bytes para o endereço 0 **de cada banco** e roda com **D6=1 (sem área comum)**. Como o código existe no mesmo endereço em todos os bancos, ele continua rodando depois de trocar de banco. | ~255 páginas por banco detectado (até 8 bancos) |
| `RAMWRK0/1.DVR`, `DISK35`, `PDOSHD`, `PDOSMLI`… | PCPI ProDOS 2 | usam memória do **Apple** (RamWorks) e dispositivos ProDOS a partir do CP/M | — |

**Conclusão:** para o CP/M ganhar um drive A: de 392K hoje, basta rodar o `INSTALL`, carregar o `RDSK512.DVR` e regravar o sistema. Detalhe útil: como nem o reset "quente" nem o power-up da ROM tocam nos bancos 1–7, **o conteúdo do RAM disk deve sobreviver a Ctrl-Reset e a reboots do CP/M**. O `READ.ME` do Hirsch confirma isso para a ida e volta CP/M↔ProDOS. Ainda falta confirmar na bancada se o boot a frio do CP/M reformata o RAM disk. Ao desligar, o conteúdo se perde, e é aí que entra a ideia da bateria (§5.4).

---

## 3. Gargalos e números

| Caminho | Hoje | Limite teórico (só software) | Observação |
|---|---|---|---|
| CPU Z80 | 20 MHz, 0 wait | — | original: 6 MHz + 1 wait em M1 ≈ 5,2 MHz efetivos |
| Byte Z80 → 6502 | 21 ciclos 6502 ≈ 48 KB/s | 8 ciclos ≈ **125 KB/s** (rajada desenrolada) | o Z80 atende em 2,5 µs, mas duas leituras do 6502 a 1 MHz ficam no mínimo ~4 µs separadas |
| Byte 6502 → Z80 | ~21 ciclos | ~8 ciclos | idem |
| Bloco ProDOS (512 B) | ~10,5 ms | ~4,1 ms | |
| Warm boot (5,5K) | ~0,12 s + overhead | < 1 ms (cópia de banco) | |
| Setor do RAM disk CP/M | ~0,27 ms | — | já é rápido; o que pesa é a console |
| Console | 1 comando por caractere + emulação de terminal no 6502 | ver §5.1 | é o gargalo que se sente |

**Por que o "modo rajada" é seguro a 1 MHz:** o pior caso do 6502 é `LDA $C0E0 / STA abs` repetido, 8 ciclos ≈ 7,8 µs por byte. Mesmo duas leituras seguidas ficam ≥ 3,9 µs separadas, e o Z80 (com `DI`) repõe o byte em 2,5 µs. Basta fazer **um** poll antes do bloco e o resto vai às cegas.

**Onde não é seguro:** num **IIgs em modo rápido** ou com acelerador (Zip, TransWarp). No IIgs os acessos de I/O de slot são sincronizados a 1 MHz, mas as instruções entre eles rodam a 2,8 MHz, e a margem cai para perto de 2,5 µs. O driver precisa detectar isso (ou o usuário escolher) e voltar ao modo com poll. A solução de hardware definitiva é o **RDY** (§5.3).

---

## 4. Problemas e riscos que encontrei

### 4.1 Oscilador com 74HC00 (U6C/U6D, R2 9,1M, R3 5K6)

Um oscilador Pierce feito com NANDs **bufferizadas** (o HC00 tem três estágios internos) a 20 MHz tem ganho e fase demais. Ele oscila ou não dependendo do lote, ou pega em sobretom. Bate exatamente com "só o SN74HC00N da TI, e nem todos". As opções:

- **Oscilador encapsulado de 20 MHz, 5 V CMOS** (DIP-8/14 ou meia-lata), direto no pino 6 do Z80. É o mais simples e confiável. O pino de CLK do Z80 exige nível alto ≥ VCC−0,6 V, por isso **não** dá para gerar o clock no CPLD de 3,3 V sem um buffer.
- Ou trocar U6 por **74HCU04** (inversor sem buffer, feito para isso). Mas U6 também faz o `mem_top` (U6B), então seria preciso um chip a mais ou reaproveitar uma porta.
- Mantendo o HC00: R3 maior (1–2,2k em série na saída) e um ressonador com capacitores internos costumam estabilizar. É paliativo.

### 4.2 Tempo de acesso da memória a 20 MHz

Num ciclo M1 o Z80 amostra o dado na **subida de T3**. O /MREQ cai meio ciclo depois do início de T1. Contando o atraso do Z80, os 7,5–10 ns do CPLD (gerando o /CE) e o setup do dado, sobram **na casa de 30–35 ns** de /CE para dado. Isso é uma estimativa, a confirmar com o datasheet Z84C0020 que você tiver.

| Chip | Especificação | Situação a 20 MHz |
|---|---|---|
| AS6C4008-55 | tACE 55 ns | fora da especificação; funciona na prática |
| DS1245AB-85 (esquema de 2009, pensado para 10 MHz) | 85 ns | bem fora |
| EPROM 27C512-45 | 45 ns | no limite, mas só roda no boot |

Opções, da mais barata à mais cara:

1. **1 wait state só em M1**, como a PCPI fazia. Custa ~10–15% de velocidade e dá +50 ns. Precisa de um pino do CPLD no /WAIT do Z80: o do NMI serve (§5.3).
2. **SRAM rápida de 5 V** (AS7C4096A-12/15, 512K×8, SOJ-36/TSOP) numa plaquinha adaptadora DIP-32.
3. Clock de **16 MHz**.
4. Antes de qualquer coisa, **medir a margem**: rodar o teste de memória da ROM (cmd F0h, ou deixar entrar no burn-in) com a placa aquecida (soprador a ~50 °C) ou com um oscilador de 22–24 MHz. Se passar com folga, dá para ficar como está. No 16702B dá para medir diretamente /MREQ → dado válido em M1.

### 4.3 BOM vs. instruções

A BOM pede "U9 / U10 - 74HC574". As instruções e a página do Freed dizem **HCT ou LS**: as entradas D vêm do barramento do Apple (TTL, V_OH ≈ 2,7 V) e o clock/OE vem do CPLD a 3,3 V. O V_IH do HC a 5 V é 3,5 V. **Corrigir a BOM para 74HCT574.**

### 4.4 CPLD sem pinos livres

Contei os 34 I/O do XC9536XL-PC44 no esquema: AA0–AA2, IOSEL, DEVSEL, R/W, A_res, D0–D3, D6, D7 (Z80), AD7, A5–A7, A15, mem_top, /IORQ, /MREQ, /RD, /WR, ROM_CE, RAM_CE, A16–A18, toz80_oe/clk, to65_oe/clk, RES_z80, NMI_z80. **Todos ocupados.** Em lógica há folga: ~7 registradores mais ~14 saídas combinatórias, uns 20–25 das 36 macrocélulas.

- O **XC9572XL-PC44 é pino a pino compatível** e dá 72 macrocélulas (útil para registradores extras), mas não acrescenta pinos.
- O `JED` da pasta (lido pelo PG4UW em 2019) não tem como ser conferido contra o `pcpi_intf.v` sem recompilar. Sugiro instalar o **ISE 14.7 WebPACK** (há uma VM oficial para Windows 10), recompilar a v2.1 e comparar os fuses. Assim se descobre, entre outras coisas, se o seu chip foi gravado com `HAVE_NMI`.

### 4.5 Recompilar para o XC9536 de 5 V (as suas ~200 peças)

Dá, com cuidados:

- O XC9536 e o XC9536XL em PLCC44 têm a **mesma pinagem** (JTAG, GCK, GSR, GTS, VCCINT 21/41, VCCIO 32 e GND). **Confira nos dois datasheets antes de soldar.**
- O 9536 **exige VCCINT = 5 V**. É preciso tirar o LM317 (U8) e jumpear IN→OUT, porque o LM317 não entrega 5 V a partir de 5 V. Com VCCIO a 5 V, as saídas passam a ser 5 V CMOS (melhor para o CLK dos 574 e para o Z80).
- O código Verilog não muda (mesmas 36 macrocélulas). No ISE é só trocar o dispositivo.
- O risco é o que o Freed descreveu: o 9500 de 5 V é bem mais frágil a ESD, e esta placa tem vários pinos do CPLD ligados direto ao conector de borda. Vale manusear com pulseira e não deixar a placa solta fora do slot.

---

## 5. Melhorias propostas, por nível de esforço

### 5.1 Nível 0: só software, placa como está

**a) Ativar o que já existe.** `RDSK512.DVR` no `DRIVERS` (com o RAM disk como **A:** o warm boot fica mais rápido) e `DOSRDSK` para o DOS 3.3. Para ProDOS, o kit do Hirsch (`PCPIBOOT`, `PDOSXFER`) permite sair do CP/M para o ProDOS e voltar **sem perder o RAM disk**.

**b) RAM disk para ProDOS (novo, e o que mais vale a pena).**

- **Lado 6502:** um programa `.SYSTEM` que instala um *block driver* ProDOS (como os drivers da RamWorks fazem), registra o dispositivo no slot da placa (DEVADR/DEVLST) e responde a STATUS/READ/WRITE/FORMAT.
- **Lado Z80:** um servidor no estilo do `DOSRDSK`. É copiado para a página 0 de cada banco e roda com D6=1, de modo que cada banco fica com **64K úteis**. O 6502 o envia pela ROM atual (cmd 2 e cmd 3) na primeira vez.
- **Capacidade:** bancos 1–7 = **448K** (ou 7×56K = 392K se for para dividir com o CP/M). Dá até para **particionar** por banco, por exemplo bancos 1–3 para o CP/M e 4–7 para o ProDOS.
- **Velocidade:** com poll ~10 ms por bloco; em rajada ~4 ms por bloco (~125 KB/s), mais rápido que qualquer disco do Apple II de 8 bits fora as placas de memória nativas.
- Com isso a RAM da placa vira um volume ProDOS normal (para o AppleWorks como disco de dados, para o Copy II+, para o BASIC.SYSTEM) **enquanto o CP/M não está rodando**. Uma "expansão de memória" no sentido da RamWorks (o 6502 enxergando a RAM no espaço de endereços) não é possível com esta arquitetura de caixa de correio. Bloco a bloco, sim.

**c) Modo rajada no host CP/M.** Reescrever as rotinas `$B386`/`$B3B6` do host 6502 (e as equivalentes da BIOS Z80 com `DI`, para timing determinístico) para blocos: um poll e depois 256/512 bytes às cegas. Isso acelera disco, warm boot e a cópia de arquivos ProDOS↔CP/M. É preciso uma chave de configuração para IIgs/acelerador.

**d) Cache do CCP num banco.** Reservar 6K num banco (ou na área comum, se o jumper for de 16K) e copiar o CCP+BDOS para lá no cold boot. O warm boot passa a ser um `LDIR` com troca de banco, em vez de 5,5K pela caixa de correio.

**e) Cache de trilha para o Disk II e o ProDOS.** A BIOS lê setor a setor. Um driver que lê a **trilha inteira** (4K) para um banco e serve os setores seguintes da RAM corta muito o tempo de leitura de arquivos em disquete, porque o 6502 não perde rotações esperando o próximo setor. Escrita: *write-through*, por segurança.

**f) Console.** O custo real está na emulação de terminal (SFTVIDEO) e, no //e de 80 colunas, na troca de bancos de vídeo, tudo no 6502. Duas ideias:
- Mover a **interpretação das sequências de escape para o Z80** (que tem tempo de sobra) e mandar para o 6502 só "escreve isto na posição X,Y" e "rola a tela".
- Juntar os caracteres em **blocos** (uma linha por comando) em vez de um comando por caractere.

Antes de fazer isso, vale **medir** com o 16702B o tempo por caractere no `TYPE` de um arquivo grande, para saber quanto vem do handshake e quanto da emulação.

### 5.2 Nível 1: EPROM nova ("ROM 2.0"), sem mexer em hardware

A EPROM tem ~62K livres. Mantendo **os comandos 0–5 e F0h idênticos** (o host da PCPI e o `DOSRDSK` continuam funcionando), dá para acrescentar:

- **Comandos de bloco** com endereço de 19 bits (banco + offset) e tamanho de 16 bits. A ROM copiaria uma rotina para a área comum, desligaria a shadow ROM (`OUT 60h,0`) e acessaria qualquer byte dos 512K. Assim o servidor de RAM disk do ProDOS (§5.1b) fica **embutido**, sem upload.
- **Transferência em rajada** nativa, com o tamanho do bloco negociado no cmd 0 (a ROM responderia com uma versão nova).
- **"Não destrua meus bancos"**: hoje isso já vale, mas formalizar com uma assinatura por banco (cabeçalho com CRC) permite ao software saber se o RAM disk é válido depois de um reset ou, com bateria, depois de desligar.
- **CP/M na ROM**: guardar CCP+BDOS+BIOS (e até um `DRIVERS` padrão) na EPROM. O host 6502 ainda precisa vir de algum lugar (disco, ou a ROM de slot do §5.4), mas o warm boot e o cold boot do lado Z80 deixam de depender do Apple.
- **Monitor Z80** acessível pelo Apple (dump, edição, I/O de portas, teste de bancos) e um **teste de bancos 1–7** que hoje não existe (a ROM só testa o banco 0).
- **Boot rápido**: encurtar o timeout de ~2 minutos do burn-in e o teste de RAM no power-up.

### 5.3 Nível 2: CPLD reprogramado mais 1–2 fios

Como não há pinos livres, o candidato é o **pino do NMI** (constante em 1). Corta-se a trilha até o pino 17 do Z80 e leva-se um fio para:

- **/WAIT (pino 24)**, que no cobre está ligado **direto em +5 V** (o R7 puxa só o /INT; corrigido na v2), então é preciso cortar essa trilha e pôr um pull-up, com duas funções selecionáveis por um bit de configuração:
  1. **wait state em M1** (§4.2), para operar dentro da especificação com a RAM de 55 ns;
  2. **handshake por hardware do lado Z80**: um `IN 20h` com a caixa vazia ou um `OUT 00h` com a caixa cheia seguram o Z80 até o 6502 agir. A BIOS passa a usar `INIR`/`OTIR` (21T por byte, sem poll) e o código fica menor e mais simples. Cuidado: com o Apple desligado ou travado, o Z80 também trava. Isso pede um timeout no CPLD.
- **ou /INT (pino 16)**: interrupção quando o 6502 esvazia a caixa (ou a enche). Com isso a console vira **assíncrona** (fila circular no Z80, enviada pela interrupção) e o programa em CP/M continua computando enquanto o 6502 desenha. A BIOS já liga IM2 com I=FFh, então só falta o vetor.

Outras mudanças só de lógica (cabem nas macrocélulas que sobram, ou num XC9572XL):

- **Janela de 16K**: em vez de "banco inteiro + área comum", um registrador extra mapearia **qualquer página de 16K dos 512K** numa janela fixa (por exemplo 8000–BFFF). O RAM disk deixa de precisar de `DI` e de trampolim por banco e passa a ter **448K contíguos** sem perder o TPA. Mantém-se a porta C0h compatível e usa-se A0h ou 80h para a janela. Pede software novo (BIOS e driver).
- **Leitura do registrador de banco** (por exemplo em `IN C0h`): pediria pinos de dados que não existem. Fica para a placa nova.
- **Decodificação completa das portas** (hoje 00h–1Fh são todos a porta 00h, etc.), para deixar espaço limpo a periféricos futuros (CTC, SIO, USB). Também pede pinos, então placa nova.

### 5.4 Nível 3: revisão da placa (v3)

Se for fazer uma placa nova, eu juntaria:

1. **ROM de slot do lado Apple** (por exemplo uma 28C64 ou 27C64 em $Cn00 + $C800, decodificada por IOSEL/IOSTROBE com AA0–AA10). É a mudança que mais transforma o uso:
   - `PR#n` dá **boot direto no CP/M sem disquete**: a ROM de slot puxa o host 6502 e o CP/M da EPROM do Z80 pela caixa de correio.
   - O ProDOS **reconhece a placa sozinho como dispositivo de bloco** (assinatura $Cn01/$Cn03/$Cn05/$Cn07), e o RAM disk de 448K aparece como volume sem carregar driver.
   - Dá para ter um menu: "CP/M / RAM disk / monitor / teste".
2. **RDY do barramento Apple (pino 21) no CPLD**: o 6502 é congelado ao ler $C0n0 com a caixa vazia. A rajada fica segura em qualquer velocidade (IIgs rápido, Zip), sem detectar CPU. No 6502 NMOS o RDY só segura ciclos de leitura, o que basta para a direção Z80→6502. A direção 6502→Z80 é coberta pelo /WAIT no Z80.
3. **/WAIT e /INT do Z80 ligados ao CPLD** (§5.3) e **CPLD maior** (XC95144XL TQFP100, ou um MAX II/ATF1508 de 5 V), com o barramento de dados Z80 inteiro no CPLD (registradores legíveis).
4. **Oscilador encapsulado** e **SRAM rápida** (ou wait em M1 configurável).
5. **Bateria**: DS1250 (NVSRAM 512K) ou AS6C4008 com um supervisor tipo DS1210 e CR2032. O RAM disk de 448K vira **um disco persistente** (o "SSD" do Apple II CP/M). A ROM 2.0 com assinatura por banco (§5.2) cuida da validade.
6. **Periféricos no próprio Z80**, já previstos pelo Freed (U4 FTDI e U11 GAL) ou pelo "SIO Project" da Klein/Baker que está na sua pasta: uma **serial de alta velocidade** direto no Z80 (CTC + SIO, ou um 16C550), com terminal e Kermit/IMP rodando a 115200 sem passar pelo 6502. Um **RTC** para datar arquivos (o PCPI-ProDOS já tem a chamada de relógio).
7. **CTC Z80** em 80h–83h, como no original, que dá timer e interrupção periódica e reativa o $C0n6 (o 6502 interromper o Z80).

---

## 6. Ordem sugerida

1. **Medir antes de mudar** (você pode fazer de casa, eu acompanho pelo 16702B ou pelo DSO): margem do clock (forma de onda e duty no pino 6 do Z80) e margem de memória (teste F0h aquecendo a placa).
2. **Trocar o oscilador** por um encapsulado e corrigir a BOM (HCT574). É barato e acaba com a loteria do 74HC00.
3. **Ativar o `RDSK512.DVR`** e testar o RAM disk de 392K no CP/M, incluindo a persistência a Ctrl-Reset.
4. **Escrever o RAM disk ProDOS** (servidor Z80 por upload mais driver 6502), primeiro com poll e depois em rajada. É o item de maior retorno e não toca em hardware.
5. **ROM 2.0** com comandos de bloco e o servidor embutido.
6. **CPLD v2.2** (recompilar no ISE 14.7): wait em M1 pelo pino do NMI e, se quiser, a janela de 16K.
7. **Placa v3** com ROM de slot, RDY, bateria e serial.

---

## 7. Arquivos desta análise

- `Appli-Card_analise_v2.md`: este documento (a v1 continua na pasta)
- `appli_clone_v1.kicad_pro` / `.kicad_sch`, `appli_clone_esquema_v1.pdf`, `levantamento_v1.pdf`, `appli_clone_netlist_v1.csv`: esquema levantado dos gerbers
- `rom_pcpi_boot_v1.lst`: desmontagem comentável da ROM Z80 (0000–07FF)
- `bios_starcpm_F200_v1.lst`: desmontagem da BIOS Z80 (F200–FFFF)
- `host6502_B000_v1.lst`: desmontagem do host 6502 residente ($B000–$B6FF)
- `dosrdsk_servidor_z80_v1.lst`: servidor Z80 de RAM disk do DOSRDSK
- `manual_OEM_PCPI_OCR_v1.txt`: OCR do manual OEM da PCPI (o PDF é escaneado). Tem erros de OCR, mas dá para buscar texto.
