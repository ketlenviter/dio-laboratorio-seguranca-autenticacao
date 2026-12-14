# 🔐 Laboratório de Cibersegurança — Força Bruta e Autenticação

## 📌 Introdução
A segurança da informação é fundamental para proteger dados e evitar acessos não autorizados. Entre as principais ameaças relacionadas aos mecanismos de autenticação, destacam-se os ataques de força bruta e outras técnicas de comprometimento de credenciais, que exploram vulnerabilidades como a utilização de senhas fracas, previsíveis ou reutilizadas.

O estudo dessas técnicas em ambientes controlados é fundamental para compreender os riscos associados aos mecanismos de autenticação, identificar vulnerabilidades e desenvolver medidas de prevenção que contribuam para a proteção dos sistemas e das informações.

## 🎯 Objetivos
### Objetivo geral
O presente projeto tem como finalidade analisar e documentar vulnerabilidades relacionadas aos mecanismos de autenticação e às técnicas de força bruta. Com o auxílio de ferramentas como Medusa e Nmap, foram realizadas simulações em ambiente controlado, a fim de desenvolver conhecimentos tanto em segurança ofensiva quanto defensiva.

### Objetivos específicos
- Compreender as ferramentas, os processos e as técnicas relacionados aos ataques de força bruta.
- Identificar os riscos associados à utilização de senhas fracas, previsíveis e reutilizadas.
- Analisar os mecanismos de autenticação dos serviços FTP, SMB e de aplicações web.
- Compreender os impactos das vulnerabilidades de autenticação na segurança dos sistemas.
- Propor medidas de prevenção e mitigação dos riscos identificados.
- Documentar os procedimentos, resultados e conhecimentos adquiridos durante o projeto.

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

## 📚 Fundamentação teórica


## 🔍 Estudos de caso

### 1. Autenticação FTP

### 2. Autenticação Web — DVWA

### 3. Autenticação SMB e Password Spraying

## 🛡️ Medidas de prevenção

## 📊 Resultados e evidências

## 📝 Conclusão
