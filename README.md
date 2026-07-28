# 🌐 Transporte Transparente de Camada 2 com MPLS L2VPN / VPLS (MikroTik RouterOS v7)

Este repositório contém a documentação, diagramas e arquivos de configuração de um laboratório prático de **MPLS L2VPN (VPLS)** desenvolvido no ambiente **EVE-NG**, utilizando roteadores **MikroTik com RouterOS v7**.

O objetivo do projeto é simular o transporte transparente de Camada 2 (L2) para um cliente corporativo através da infraestrutura de um Provedor de Serviços (ISP), permitindo que duas filiais se comuniquem diretamente na mesma sub-rede IP como se estivessem conectadas ao mesmo switch físico.

## 📐 Arquitetura da Topologia

![topologia](./topology.png)

A rede adota o modelo padrão de arquitetura de Provedor de Serviços: **CE - PE - P - PE - CE**.

### 🏷️ Papel dos Dispositivos:
* **CE (Customer Edge):** Roteadores/Switches das filiais do cliente (`CE-01` e `CE-02`), responsáveis por separar e encaminhar o tráfego das **VLANs 10 e 20**.
* **PE (Provider Edge):** Roteadores de borda do provedor (`PE-01` e `PE-02`), onde o túnel **VPLS** é estabelecido para encapsular o tráfego do cliente.
* **P (Provider):** Roteadores de trânsito/core do provedor (`P-01` e `P-02`), responsáveis apenas pelo roteamento de pacotes rotulados (MPLS).


## 🛠️ Tecnologias e Protocolos Utilizados

* **Ambiente de Simulação:** EVE-NG
* **Sistema Operacional:** MikroTik RouterOS v7
* **IGP (Interior Gateway Protocol):** OSPF (Área Backbone 0) para conectividade L3 interna entre as Loopbacks dos PEs e Ps.
* **Sinalização MPLS:** LDP (Label Distribution Protocol) para distribuição de rótulos e formação dos LSPs (*Label Switched Paths*).
* **VPN de Camada 2:** VPLS (*Virtual Private LAN Service*) com IDs de circuito idênticos (`vpls-id=65000:1`).
* **Tratamento de VLANs:** Bridges com `vlan-filtering=yes` ativado para isolamento e segregação das VLANs 10 e 20.

## ⚙️ Estrutura de Configuração

### 1. Backbone (OSPF & LDP)
* Configuração de interfaces PTP (`/31`) e interfaces Loopback (`10.255.255.x/32`).
* OSPF ativo no Core para roteamento de todas as Loopbacks.
* LDP habilitado apontando o `lsr-id` para a IP de Loopback de cada equipamento.

### 2. Borda MPLS (PEs - VPLS)
* Interface VPLS vinculada a uma Bridge de transporte (`bridge-vpls`).
* Ativação de `vlan-filtering` nas Bridges dos PEs para garantir o controle de acesso e tag de tráfego.
* Mapeamento de portas físicas (`ether3`) e do túnel VPLS (`vpls1`) para permitir o tráfego das VLANs 10 e 20.

### 3. Acesso do Cliente (CEs)
* Configuração de portas de acesso (*untagged*) para conectar hosts/PCs nas VLANs 10 (PVID 10) e 20 (PVID 20).
* Enlace *Trunk* (*tagged*) entre o CE e o PE encaminhando ambas as VLANs.

## ✅ Validação e Testes Realizados

![ospf](./ospf-routes.png)

1. **Conectividade IP & Roteamento Interno:** Validação de vizinhança OSPF e tabelas LDP preenchidas em todas as caixas P e PE.

![mac-vlan](./mac-vpls.png)

2. **Encapsulamento L2:** Teste de troca de pacotes ARP entre os hosts situados no `CE-01` e `CE-02`.

![ping-vlan](./ping-vlan.png)

3. **Comunicação de Ponta a Ponta:**
   * Ping bem-sucedido entre hosts da **VLAN 10** em filiais distintas.
   * Ping bem-sucedido entre hosts da **VLAN 20** em filiais distintas.
   * Traceroute confirmando entrega em **1 único salto lógico** (transparência de Camada 2).

## 📂 Arquivos no Repositório

* `p01.txt` — Configuração do Roteador P-01
* `p02.txt` — Configuração do Roteador P-02
* `pe01.txt` — Configuração do Roteador PE-01
* `pe02.txt` — Configuração do Roteador PE-02
* `ce01.txt` — Configuração do Switch/Roteador CE-01
* `ce02.txt` — Configuração do Switch/Roteador CE-02
