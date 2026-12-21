# Monitoramento-de-redes-com-zabbix-pfsense


# 🛡️ Laboratório de Monitoramento e Segmentação de Rede (Zabbix + pfSense + DMZ)

Este repositório documenta a implementação e configuração de um laboratório prático de monitoramento de infraestrutura e segmentação de rede, utilizando **pfSense** como firewall/roteador, **Zabbix Server** para coleta de métricas e **hosts LAN** monitorados, mantendo uma **DMZ isolada** por boas práticas de segurança.

<img width="1920" height="983" alt="zabbix_00" src="https://github.com/user-attachments/assets/ab0269ac-a19d-465b-9ab6-f23867dd5ee2" />

---

## 🎯 Objetivo do Projeto

* Implantar uma arquitetura de rede segmentada (**LAN** e **DMZ**) gerenciada por um firewall **pfSense**.
* Configurar um servidor central de monitoramento com **Zabbix** para acompanhar a disponibilidade e o desempenho dos ativos da rede local.
* Integrar hosts **Linux** e **Windows** via **Zabbix Agent2** e o firewall **pfSense** via **SNMPv2**.
* Aplicar o princípio de isolamento de segurança, mantendo um ambiente vulnerável intencionalmente isolado na DMZ sem agentes de monitoramento.

---

## 🏗️ Arquitetura e Topologia

A rede foi dividida em dois segmentos principais atrás do pfSense:

* **LAN (Rede Interna):** Onde residem o servidor de monitoramento e as estações de trabalho.
* **DMZ (Zona Desmilitarizada):** Rede isolada destinada a testes de segurança, sem comunicação direta ou agentes voltados para o Zabbix Server.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/16e47ed0-3512-4a8d-ac9d-a1eb604a232f" />

### Inventário de Hosts

| Host / VM | Sistema Operacional | Zona | Método de Monitoramento | Porta / Protocolo |
| :--- | :--- | :--- | :--- | :--- |
| **pfSense** | FreeBSD / pfSense | Gateway | SNMPv2 | `161/udp` |
| **Zabbix Server** | Ubuntu Server | LAN | Local / Zabbix Server | `10050/tcp` |
| **Ubuntu Desktop** | Ubuntu Desktop | LAN | Zabbix Agent2 | `10050/tcp` |
| **Windows 10** | Windows 10 | LAN | Zabbix Agent2 | `10050/tcp` |
| **Metasploitable 2** | Linux (Vulnerável) | DMZ | *Excluído (Isolamento)* | N/A |

---
<img width="1920" height="983" alt="ZAbbix18" src="https://github.com/user-attachments/assets/2a91bc6e-f685-4ea1-a889-3d95216534da" />

## 🔒 Decisão de Segurança: Por que a DMZ ficou sem monitoramento?

O host **Metasploitable 2** (na DMZ) foi propositalmente **excluído do Zabbix**. Em cenários reais, instalar agentes em máquinas propositalmente vulneráveis ou expostas na DMZ e abrir portas de retorno para a rede interna (**LAN**) amplia a superfície de ataque caso a DMZ seja comprometida. Manter a segmentação rígida foi priorizado neste laboratório.

---

## ⚙️ Principais Configurações Realizadas

### 1. pfSense (SNMP)
## 🛡️ Por que monitorar o pfSense?
O **pfSense** atua como o gateway e firewall central do laboratório, sendo o principal ponto de controle de tráfego entre a rede interna (**LAN**), a internet (**WAN**) e a zona isolada (**DMZ**). Monitorá-lo via **SNMPv2** no Zabbix é fundamental porque:

* **Disponibilidade crítica:** qualquer indisponibilidade no firewall derruba a comunicação de toda a rede; alertas rápidos garantem visibilidade imediata sobre quedas ou reinicializações inesperadas.
* **Análise de tráfego e gargalos:** acompanhar o consumo de banda nas interfaces de rede ajuda a identificar picos de uso, lentidões ou tráfego anômalo.
* **Saúde do sistema:** métricas de CPU, memória e *uptime* permitem validar se o firewall tem recursos suficientes para sustentar as regras de roteamento e filtragem sem perda de desempenho.
* **Segurança proativa:** alterações bruscas no volume de pacotes ou no comportamento das interfaces podem indicar falhas de configuração ou tentativas de acesso indevidas.

### 2. Zabbix Server e Agentes (LAN)
* Zabbix Server configurado e acessível via interface web (`/zabbix`).
* Instalação do **Zabbix Agent2** no **Ubuntu Desktop** e no **Windows 10**, apontando o parâmetro `Server=` para o IP estático da LAN do Zabbix Server.
* Hosts cadastrados no painel do Zabbix com templates compatíveis para coleta de CPU, memória, disco e tráfego de rede.

---

## 🛠️ Desafios e Troubleshooting

Durante a construção do laboratório, alguns problemas reais foram diagnosticados e resolvidos:

* **Falha de serviço no `zabbix-agent2`:** O agente apresentava erros de inicialização (`exit-code`) por parâmetros incorretos no arquivo de configuração. A correção envolveu limpar a configuração e garantir o IP correto do Zabbix Server.
* **Configuração de rede (Netplan):** Ajuste do IP estático/mapeamento DHCP no Ubuntu Server para manter a comunicação estável com os agentes.
* **SNMP em vermelho no pfSense:** Diagnóstico passo a passo validando:
  * Serviço `snmpd` ativo e escutando na interface **LAN** do pfSense.
  * Teste direto de resposta pelo terminal do Zabbix Server usando `snmpwalk`.
  * Alinhamento exato entre a *Read Community String* do pfSense e a macro `{$SNMP_COMMUNITY}` configurada no host do Zabbix.

Sou Luiz em constante aprendizado e aberto a dicas, feedbacks e sugestões.
