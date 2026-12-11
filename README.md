# Projeto de Cybersegurança — Segmentação de Rede de um Hotel

## Sobre o projeto

Projeto acadêmico desenvolvido no **Cisco Packet Tracer** para representar uma rede de hotel com separação entre a rede administrativa e a rede destinada aos hóspedes.

O objetivo é aplicar conceitos básicos de segurança de redes, reduzindo o acesso dos dispositivos de hóspedes aos recursos internos da administração.

## Topologia

A rede simulada contém:

- **1 roteador Cisco 2911 (R1)** — interliga as duas redes.
- **2 switches Cisco 2960** — conectam os dispositivos de cada ambiente.
- **Rede administrativa**:
  - Servidor de reservas (`SRV-RESERVAS`);
  - Computador da gerência (`PC-GERENCIA`);
  - Computador da recepção (`PC-RECEP`).
- **Rede de hóspedes**:
  - `PC-QUIOSQUE1`;
  - `PC-QUIOSQUE2`.

![Topologia da rede do hotel](imagens/topologia-rede.png)

## Endereçamento e segmentação

A organização de endereços utilizada no projeto foi:

| Ambiente | Rede |
|---|---|
| Administração | `192.168.1.0/24` |
| Hóspedes | `192.168.2.0/24` |

A separação em redes distintas permite aplicar regras de controle de tráfego entre os ambientes.

## Recursos de segurança trabalhados

- **ACL (Access Control List):** listas de controle de acesso utilizadas para permitir ou bloquear tráfego conforme as regras configuradas no roteador.
- **Proteção da rede administrativa:** a política do projeto busca impedir que a rede de hóspedes acesse os recursos internos da administração.
- **Controle de acesso ao roteador:** foi trabalhada uma regra específica para restringir o acesso de gerenciamento ao equipamento.
- **SSH versão 2:** configuração de acesso remoto seguro ao roteador, em vez de depender de acesso remoto sem criptografia.

> Observação: a descrição acima documenta os objetivos e recursos informados durante o desenvolvimento do trabalho. Para comprovar o funcionamento, consulte as configurações no arquivo `.pkt` e registre os testes descritos abaixo.

## Como abrir o projeto

1. Instale e abra o **Cisco Packet Tracer**.
2. Acesse `arquivo-packet-tracer/rede-hotel-seguranca.pkt`.
3. Aguarde a topologia carregar.
4. Abra o roteador `R1` para consultar as configurações.
5. Verifique as ACLs, as interfaces e a configuração de SSH.

## Testes recomendados

Registre os resultados no Packet Tracer antes de marcar cada teste como concluído:

| Teste | Resultado esperado |
|---|---|
| Comunicação entre dispositivos da administração, conforme o projeto | Validar conectividade necessária |
| Tentativa de acesso da rede de hóspedes ao servidor administrativo | Deve ser bloqueada pela política de segurança |
| Acesso de gerenciamento ao roteador a partir do PC autorizado | Deve ser permitido |
| Acesso de gerenciamento ao roteador a partir de um PC não autorizado | Deve ser bloqueado |
| Conexão SSH usando a versão configurada | Validar acesso seguro ao roteador |

**Importante:** os resultados devem ser confirmados no simulador. Não marque um teste como aprovado sem executá-lo.

## Arquivos do repositório

```text
projeto-cyberseguranca-hotel/
├── README.md
├── arquivo-packet-tracer/
│   └── rede-hotel-seguranca.pkt
└── imagens/
    └── topologia-rede.png
```

## Tecnologias e conceitos

- Cisco Packet Tracer
- Roteamento IPv4
- Redes privadas e endereçamento IPv4
- Switches e roteadores Cisco
- ACL (Access Control List)
- SSH versão 2
- Segmentação e controle de acesso em redes

## Aprendizados

O projeto permite praticar a organização de uma rede, a separação de ambientes com diferentes níveis de confiança e o uso de regras de controle de acesso para reduzir a exposição dos recursos internos.

---

**Projeto acadêmico para fins de estudo e portfólio.**
