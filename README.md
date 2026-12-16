# 🔐 Laboratório de Cibersegurança — Força Bruta e Autenticação

## 📌 Introdução

Entre as principais ameaças relacionadas aos mecanismos de autenticação, destacam-se os ataques de força bruta e outras técnicas de comprometimento de credenciais, que exploram vulnerabilidades como a utilização de senhas fracas, previsíveis ou reutilizadas.

O estudo dessas técnicas em ambientes controlados é fundamental para compreender os riscos associados aos mecanismos de autenticação, identificar vulnerabilidades e desenvolver medidas de prevenção que contribuam para a proteção dos sistemas e das informações.

## 🎯 Objetivo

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

## 🔍 Estudos de caso

Os estudos foram realizados em ambiente virtualizado e controlado. As atividades tiveram como finalidade compreender as vulnerabilidades relacionadas aos mecanismos de autenticação e analisar os riscos associados à utilização de credenciais fracas.

> [!NOTE]
> Todas as atividades foram realizadas exclusivamente para fins educacionais, em ambiente próprio e autorizado.

---

### 1. Reconhecimento do ambiente

Inicialmente, foi realizada uma análise do ambiente utilizando a ferramenta Nmap, com o objetivo de identificar os serviços disponíveis e compreender a infraestrutura do laboratório.

![Reconhecimento do ambiente](images/reconhecimento.png)

*Figura 01 — Identificação dos serviços disponíveis no ambiente virtualizado.*

A análise permitiu identificar serviços relacionados à transferência de arquivos, comunicação remota, aplicações web e compartilhamento de recursos em rede.

---

### 2. Autenticação FTP

O objetivo deste cenário foi compreender os riscos associados à utilização de credenciais fracas e senhas padrão em serviços de transferência de arquivos.

#### 2.1 Auditoria de autenticação

Durante a atividade, foi utilizada a ferramenta Medusa para avaliar a segurança dos mecanismos de autenticação do serviço FTP.

Também foram abordados os conceitos de wordlists e os riscos relacionados à utilização de credenciais previsíveis.

![Auditoria de autenticação FTP](images/ftp-01.png)

*Figura 02 — Resultado da auditoria de autenticação no serviço FTP.*

A ferramenta apresentou uma indicação de credencial válida, evidenciando uma possível fragilidade na segurança do serviço analisado.

#### 2.2 Validação do resultado

Posteriormente, foi realizada a validação do resultado apresentado pela ferramenta no ambiente controlado.

![Validação da autenticação FTP](images/ftp-02.png)

*Figura 03 — Confirmação de autenticação no serviço FTP.*

A mensagem `230 Login successful` confirmou que a autenticação foi realizada com sucesso.

#### 2.3 Análise dos resultados

O exercício demonstrou como a utilização de credenciais previsíveis pode comprometer a segurança de um servidor FTP.

Entre os possíveis impactos, destacam-se:

- Acesso não autorizado ao servidor.
- Exposição de informações confidenciais.
- Alteração ou exclusão indevida de arquivos.
- Comprometimento da integridade e da confidencialidade dos dados.

> [!WARNING]
> A utilização de credenciais fracas ou padrão representa um risco à segurança dos sistemas e das informações armazenadas.

---

### 3. Autenticação Web — DVWA

O objetivo deste cenário foi compreender o funcionamento dos mecanismos de autenticação em aplicações web e interpretar os resultados apresentados pelas ferramentas de auditoria.

#### 3.1 Dificuldades encontradas — HTTP 302

Durante os testes, foram identificadas dificuldades na interpretação das respostas HTTP retornadas pela aplicação.

![Resposta HTTP 302](images/dvwa-02.png)

*Figura 04 — Ocorrência de respostas HTTP 302 durante a auditoria.*

O código HTTP 302 representa um redirecionamento temporário. Sua ocorrência, isoladamente, não permite determinar se uma autenticação foi realizada com sucesso.

#### 3.2 Identificação de possíveis falsos positivos

Durante outra execução, foram apresentados avisos de métodos inválidos, acompanhados de múltiplas indicações de sucesso.

![Resultados inconsistentes](images/dvwa-01.png)

*Figura 05 — Avisos de métodos inválidos e resultados inconsistentes.*

As inconsistências observadas comprometeram a confiabilidade dos resultados apresentados pela ferramenta.

> [!IMPORTANT]
> Um falso positivo ocorre quando uma ferramenta indica uma condição como verdadeira, embora ela não tenha sido efetivamente confirmada.

#### 3.3 Resultado posterior da auditoria

Em uma avaliação posterior, realizada no módulo de exercícios de autenticação do DVWA, a ferramenta apresentou uma indicação individual de sucesso.

![Resultado da auditoria Web](images/dvwa-03.png)

*Figura 06 — Resultado posterior da auditoria de autenticação Web.*

O resultado foi uma credencial válida, permitindo o acesso ao formulário. 

#### 3.4 Análise dos resultados

As dificuldades encontradas durante a atividade contribuíram para o desenvolvimento dos seguintes conhecimentos:

- Interpretação de respostas HTTP.
- Identificação de possíveis falsos positivos.
- Análise crítica de resultados automatizados.
- Compreensão dos mecanismos de autenticação Web.
- Importância da validação das evidências.

---

### 4. Autenticação SMB e Password Spraying

O objetivo deste cenário foi compreender os riscos relacionados à exposição de informações de usuários e à utilização de credenciais previsíveis em ambientes corporativos.

#### 4.1 Enumeração de informações

Durante a atividade, foi utilizada a ferramenta Enum4linux para analisar as informações disponibilizadas pelo ambiente de compartilhamento de recursos.

![Enumeração de informações SMB](images/smb-01.png)

*Figura 07 — Informações disponibilizadas pelo ambiente SMB.*

A análise permitiu observar informações relacionadas aos seguintes elementos:

- Identificação da máquina virtual.
- Grupo de trabalho.
- Serviços de rede anunciados pelo sistema.
- Informações relacionadas ao NetBIOS.

#### 4.2 Password Spraying

O estudo dessa técnica permitiu compreender os riscos associados à utilização de senhas comuns em ambientes com múltiplos usuários.

#### 4.3 Análise dos resultados

A atividade demonstrou a importância de restringir a exposição desnecessária de informações sobre a infraestrutura de rede.

A evidência apresentada registra informações do ambiente SMB. A identificação de usuários válidos e o sucesso de autenticações não foram comprovados pela captura disponível.

Entre os possíveis riscos associados a esse cenário, destacam-se:

- Exposição de informações internas.
- Comprometimento de contas de usuários.
- Acesso indevido a recursos compartilhados.
- Exposição de documentos corporativos.

---

## 📝 Conclusão

O desenvolvimento deste projeto possibilitou a aplicação prática dos conhecimentos adquiridos durante o curso, proporcionando uma compreensão mais ampla sobre as vulnerabilidades relacionadas aos mecanismos de autenticação e aos riscos associados à utilização de credenciais fracas e previsíveis.

Por meio de um ambiente virtualizado e controlado, foi possível estudar diferentes cenários envolvendo os serviços FTP, HTTP e SMB, além de compreender a finalidade de ferramentas como Nmap, Medusa e Enum4linux.

Durante a realização das atividades, foram encontradas dificuldades relacionadas à interpretação de respostas HTTP, à configuração das ferramentas e à identificação de possíveis falsos positivos. Esses desafios contribuíram para o desenvolvimento do raciocínio analítico, da capacidade de resolução de problemas e da interpretação crítica dos resultados obtidos.

Os estudos também evidenciaram a importância da implementação de políticas de senhas seguras, autenticação multifator, monitoramento de acessos e gerenciamento adequado de permissões.

Por fim, a experiência contribuiu para o desenvolvimento das minhas habilidades em segurança ofensiva e defensiva, reforçando a importância da prática ética, da documentação técnica e do aprendizado contínuo na área de cibersegurança.
