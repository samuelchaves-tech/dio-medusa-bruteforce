# 🛡️ Simulação de Ataque de Força Bruta com Medusa e Kali Linux

> **Aviso Importante:** Este projeto foi desenvolvido estritamente para fins educacionais. Todo o código foi executado em um ambiente controlado e isolado (rede Host-Only no VirtualBox) com máquinas virtuais intencionalmente vulneráveis. O objetivo é entender a mecânica dos ataques de força bruta para construir defesas mais robustas.

## 📌 Sobre o Projeto

Neste desafio, explorei na prática como funcionam os ataques de adivinhação de credenciais. O objetivo foi simular um ataque de força bruta contra um serviço de FTP utilizando a ferramenta **Medusa** no **Kali Linux**, tendo como alvo a máquina **Metasploitable 2**.

O foco não foi criar uma ferramenta de ataque, mas sim entender o processo técnico e, principalmente, documentar as medidas de prevenção contra esse tipo de vulnerabilidade.

## 🛠️ Configuração do Ambiente

Para garantir a segurança e o isolamento, o laboratório foi montado da seguinte forma:

- **Máquina Atacante:** Kali Linux
- **Máquina Alvo:** Metasploitable 2
- **Rede:** VirtualBox configurada como **Host-Only** (Somente Anfitrião), impedindo que o tráfego vazasse para a internet real.
- **Ferramentas:** Medusa, Nmap e FTP client.

### 1. Reconhecimento e Verificação de Conectividade

Primeiro, verifiquei o IP da máquina atacante e da máquina alvo, e utilizei o `ping` para confirmar que elas estavam se comunicando na rede isolada.

![Verificação de IPs](images/01-rede-ips.png)

Em seguida, utilizei o **Nmap** para mapear os serviços rodando na máquina alvo, identificando a porta 21 (FTP) aberta:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

![Teste de conectividade e varredura com Nmap](images/02-ping.png)

### 2. Entendendo a Ferramenta

Antes de executar o ataque, consultei o manual do Medusa para relembrar os parâmetros disponíveis.

![Manual do Medusa](images/03-medusa-help.png)

### 3. Criação das Wordlists

Para simular o ataque, criei duas listas simples (dicionários) com possíveis usuários e senhas comuns, utilizando o comando `nano`.

![Criação das wordlists](images/04-wordlists.png)

### 4. Execução do Ataque com Medusa

Com as listas prontas, executei o Medusa apontando para o serviço de FTP (`-M ftp`). O parâmetro `-f` faz com que o ataque pare assim que encontrar a primeira credencial válida.

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -f
```

**Resultado:** O Medusa encontrou rapidamente as credenciais padrão do serviço (`msfadmin:msfadmin`). Para validar o acesso, realizei o login manual via FTP, confirmando que o ataque foi bem-sucedido.

![Ataque bem-sucedido](images/05-ataque-sucesso.png)

## 🛡️ Reflexão sobre Defesa e Mitigação

Entender como o ataque funciona é o primeiro passo para impedi-lo. A simulação mostrou que o uso de credenciais padrão e senhas fracas é um risco gravíssimo. As principais medidas de mitigação são:

- **Política de Senhas Fortes:** Exigir senhas complexas (letras, números e símbolos) e longas. Acima de tudo, nunca manter as credenciais padrão de fábrica em nenhum dispositivo ou serviço.
- **Bloqueio de Tentativas (Rate Limiting):** Implementar mecanismos que bloqueiem temporariamente o IP ou a conta após 3 ou 5 tentativas falhas de login.
- **Desativar Serviços Desnecessários:** Se o FTP não é utilizado na organização, ele deve ser desativado ou bloqueado no firewall.
- **Monitoramento e Logs:** Acompanhar os logs de autenticação para detectar múltiplas tentativas falhas em curto espaço de tempo, que é o comportamento típico de um ataque de força bruta.
- **Autenticação Multifator (MFA):** Adicionar uma camada extra de segurança, dificultando o acesso mesmo se a senha for descoberta.

## ✍️ Conclusão

Ver na prática como ferramentas como o Medusa podem quebrar senhas fracas em questão de segundos reforça a importância de uma postura de segurança ativa. A tecnologia é uma faca de dois gumes; o conhecimento técnico deve ser usado para construir sistemas mais seguros.

---

Desenvolvido por **Samuel Santos** como parte do desafio de Cibersegurança da DIO.
