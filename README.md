# 🔐 Laboratório de Cibersegurança — Força Bruta e Autenticação

## 📌 Introdução
Entre as principais ameaças relacionadas aos mecanismos de autenticação, destacam-se os ataques de força bruta e outras técnicas de comprometimento de credenciais, que exploram vulnerabilidades como a utilização de senhas fracas, previsíveis ou reutilizadas.

O estudo dessas técnicas em ambientes controlados é fundamental para compreender os riscos associados aos mecanismos de autenticação, identificar vulnerabilidades e desenvolver medidas de prevenção que contribuam para a proteção dos sistemas e das informações.

## 🎯 Objetivos
### Objetivo geral
O projeto tem como finalidade analisar e documentar vulnerabilidades relacionadas aos mecanismos de autenticação e às técnicas de força bruta. Foram realizadas simulações em ambiente controlado, a fim de desenvolver conhecimentos tanto em segurança ofensiva quanto defensiva.


## 💻 Ambiente de laboratório

### Infraestrutura
Para a realização do projeto, foi utilizado o software de virtualização Oracle VirtualBox, no qual foram instaladas duas máquinas virtuais: o Kali Linux e o Metasploitable 2.

O Kali Linux foi utilizado como ambiente de auditoria e realização dos testes de segurança. Já o Metasploitable 2 é um sistema desenvolvido com vulnerabilidades intencionais, destinado à prática de testes de segurança em ambientes controlados.

A modalidade de rede configurada foi a Host-only (Rede exclusiva de hospedeiro), permitindo a comunicação entre as máquinas virtuais e o computador hospedeiro, sem acesso direto à rede externa por esse adaptador.

> [!TIP]
> Recomenda-se a criação de snapshots antes da realização
> dos testes, permitindo restaurar o estado anterior das
> máquinas virtuais caso seja necessário.

### Máquinas virtuais

![Máquinas virtuais no VirtualBox](images/mv.png)

### Configuração de rede — Kali Linux

![Configuração de rede Kali Linux](images/kali.png)

### Configuração de rede — Metasploitable 2

![Configuração de rede Metasploitable](images/ms.png)

## 🛠️ Ferramentas utilizadas

| Ferramenta | Descrição | Finalidade no projeto |
|------------|-----------|-----------------------|
| **VirtualBox** | Software de virtualização de sistemas operacionais. | Criar e gerenciar as máquinas virtuais do laboratório. |
| **Kali Linux** | Distribuição Linux especializada em segurança cibernética e testes de segurança. | Executar ferramentas de auditoria e estudar vulnerabilidades em ambiente controlado. |
| **Metasploitable 2** | Sistema operacional desenvolvido com vulnerabilidades intencionais para fins educacionais. | Disponibilizar um ambiente vulnerável para a realização dos testes de segurança. |
| **Nmap** | Ferramenta de descoberta de dispositivos e mapeamento de redes. | Analisar a disponibilidade dos dispositivos e os serviços expostos no laboratório. |
| **Medusa** | Ferramenta de auditoria de autenticação em serviços de rede. | Estudar os riscos associados à utilização de credenciais fracas e mecanismos de autenticação inadequados. |
| **DVWA** | Aplicação web desenvolvida com vulnerabilidades intencionais para fins educacionais. | Estudar as vulnerabilidades dos mecanismos de autenticação em aplicações web. |
| **Enum4linux** | Ferramenta de enumeração de informações em ambientes Windows e Samba. | Analisar os riscos relacionados à exposição indevida de informações de usuários e recursos compartilhados. |


### 1. Autenticação FTP

### 2. Autenticação Web — DVWA

### 3. Autenticação SMB e Password Spraying

## 🛡️ Medidas de prevenção

## 📊 Resultados e evidências

## 📝 Conclusão
