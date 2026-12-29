# Packet Tracer — VLANs, DHCP centralizado e OSPF entre dois roteadores

Lab montado no Cisco Packet Tracer em 28 de dezembro de 2026, configurado por CLI e testado ponta a ponta.

## Objetivo

Montar uma rede de empresa com setores separados por VLAN, um servidor DHCP central atendendo todas as redes e um segundo roteador ligado por OSPF, com as máquinas da rede remota recebendo IP do mesmo servidor.

## Topologia

![Topologia completa](imagens/topologia-completa.jpg)

- **Router0** — roteador principal, com subinterfaces para as VLANs (router-on-a-stick)
- **Switch0 e Switch1** — switches de acesso dos setores
- **Server0** — servidor DHCP central
- **Router1** — roteador da rede remota, ligado ao Router0
- **Switch2** — switch de acesso da rede remota (PC9 e PC10)

## Endereçamento

| Rede | VLAN | Gateway | Uso |
|---|---|---|---|
| 192.168.10.0/24 | 10 — Financeiro | 192.168.10.1 | Setor Financeiro |
| 192.168.20.0/24 | 20 — RH | 192.168.20.1 | Setor RH |
| 192.168.30.0/24 | 30 — Servidor | 192.168.30.1 | Servidor DHCP em 192.168.30.2 |
| 192.168.40.0/24 | — | 192.168.40.1 | Rede remota do Router1 |
| 10.0.20.0/24 | — | — | Ligação entre Router0 e Router1 |

## O que foi configurado

### VLANs e subinterfaces

VLANs 10 (Financeiro), 20 (RH) e 30 (Servidor) criadas nos switches, com trunk para o Router0 e subinterfaces `GigabitEthernet0/0/0.10`, `.20` e `.30` usando `encapsulation dot1Q`.

![show vlan brief](imagens/show-vlan-brief.jpg)

![Subinterfaces up/up](imagens/subinterfaces-up.jpg)

### Servidor DHCP central

Server0 com IP estático 192.168.30.2 e um pool para cada rede (Financeiro, RH, Servidor e rede remota), todos começando em `.50` para não conflitar com o gateway `.1`, DNS 1.1.1.1.

![Pools DHCP](imagens/pools-dhcp.jpg)

Como o broadcast do DHCP não atravessa VLAN nem roteador, foi usado `ip helper-address 192.168.30.2` nas subinterfaces `.10` e `.20` do Router0 e na interface do Router1 voltada para as máquinas da rede remota.

![ip helper-address](imagens/ip-helper-address.jpg)

### OSPF entre os roteadores

OSPF processo 1, área 0, nos dois roteadores, anunciando as redes locais e a rede de trânsito 10.0.20.0/24.

![Adjacência OSPF em FULL](imagens/ospf-adjacencia-full.jpg)

## Testes realizados

- Ping inter-VLAN entre Financeiro e RH: OK
- Máquinas novas nas VLANs 10 e 20 pegando IP via DHCP: OK, de primeira nos dois switches
- Ping entre Router0 e Router1 pela rede de trânsito: 100% de sucesso
- PC10, na rede remota do Router1, recebendo IP do servidor central: **192.168.40.51/24**, gateway 192.168.40.1 — "DHCP request successful"

![DHCP no PC10](imagens/dhcp-pc10-sucesso.jpg)

## Problemas encontrados e resolvidos

1. **Máscara curinga no lugar errado** — `0.0.0.255` foi usado no `ip address` da subinterface; máscara curinga é do OSPF, na interface vai a máscara normal `255.255.255.0`.
2. **Cabo de trunk na porta errada** — a configuração estava certa, o cabo é que não estava na porta configurada como trunk.
3. **Pool DHCP começando no `.1`** — o primeiro endereço do pool era o próprio gateway; ajustado para começar em `.50`.
4. **`ip helper-address` na interface de trânsito** — o helper precisa ficar na interface voltada para as máquinas que pedem IP, não na ligação entre roteadores.
5. **OSPF sem anunciar a rede de trânsito** — sem `network 10.0.20.0 0.0.0.255 area 0` no Router0, não havia vizinho (`show ip ospf neighbor` vazio), sem rota até o servidor e o DHCP da rede remota não funcionava. Depois de anunciar, a adjacência fechou em FULL e o DHCP passou a entregar.

## Conceitos praticados

VLAN e trunk 802.1Q, router-on-a-stick, DHCP centralizado com `ip helper-address`, OSPF área 0 com dois roteadores, troubleshooting por isolamento (ping, `show ip ospf neighbor`, `show ip route`).
