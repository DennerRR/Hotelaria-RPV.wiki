# Índice

## 1. Introdução
### 1.1 Propósito
### 1.2 Escopo do Produto
### 1.3 Público Alvo
### 1.4 Definições

## 2. Descrição Geral
### 2.1 Perspectiva de Produto
### 2.2 Requisitos do Sistema
### 2.3 Classes de usuário e características
### 2.4 Ambiente Operacional
### 2.5 Suposições e Dependências

## 3. Diagramas
### 3.1 Diagrama de Pacotes
### 3.2 Diagrama de Componentes
### 3.3 Diagrama de Implantação
### 3.4 Diagrama de casos de uso
### 3.5 Diagrama de atividades
### 3.6 Diagrama de sequência
### 3.7 Diagrama de classes

## 4. Verificação
### 4.1 Verificação e Validação

## 5. Apêndice
### 5.1 Acrônimos e Abreviações

## 6. Outros Requisitos

# Histórico de Revisões
Nome     | Data | Modificação                     |Versão         |
:-------:|-------:|--------------------------------:|-------------------:|
 Henrico Angolera | 16/06/21 | Especificação de Requisitos | 1.0 |

# 1. Introdução
## 1.1 Propósito
Este documento tem como objetivo especificar, de forma detalhada os requisitos, diagramas além de apresentar uma visão geral sobre o produto, um sistema de controle de hotelaria.

## 1.2 Escopo do Produto
Os requisitos apresentados neste documento são de um sistema de controle de hotel internacional. O sistema permite aos usuários:
* Efetuar reserva/aluguel de quartos
* Quitar diárias, consumos, serviços e encerrar estada
* Registrar solicitação de serviços
* Gerenciar Hóspedes, Funcionários, Manutenções, Estoque e contabilidade
* Registrar Consumo
* Controlar a folha de pagamento

## 1.3 Público Alvo
Essa documentação foi desenvolvida com o intuito de ser lida pelos desenvolvedores do sistema e pelos _stakeholders_ em geral, como forma de entender melhor o seu contexto, suas funcionalidades, e seus objetivos.

## 1.4 Definições
**Stakeholder**: Stakeholders são pessoas que têm interesse na Gestão do Projeto. Os Stakeholders são peça fundamental de apoio a organização e também devem ser considerados na tomada de decisão durante o desenvolvimento do software.

# Descrição Geral
## 2.1 Perspectiva de Produto

## 2.2 Requisitos do Sistema
## 2.2.1 Requisitos Funcionais
Identificador | Descrição |
|-------------|-----------|
RF01 | ​Reservar pela web | 
RF02 | Cancelar reservas pela web|
RF03 |​ Gerenciar cadastros de clientes|
RF04 | Gerência de contabilidade|
RF05 | Gerenciar contas a pagar|
RF06 | Gerenciar de folha de pagamento|
RF07 | Calcular pontos de fidelidade|
RF08 | Reservar com pontos de fidelidade|
RF09 | Transferir pontos de fidelidade|
RF10 | Controle de estoques|
RF11 | Gerenciador almoxarifado|
RF12 | Gerenciador manutenções|
RF13 | Reservar passeio turístico|
RF14 | Gerenciar funcionários |

## 2.2.2 Requisitos não funcionais
## 2.2.2.1 Confiabilidade
**RNF01.** ​ O sistema deve ter capacidade para recuperar os dados perdidos da última operação que realizou em caso de falha.
**RNF02.** ​ O sistema deve fornecer facilidades para a realização de backups dos arquivos do sistema.
**RNF03.** ​ O sistema deve possuir senhas de acesso e identificação para diferentes tipos de usuários: administrador do sistema, funcionários do hotel e clientes que têm acesso ao sistema no hotel (em quiosques especiais).

## 2.2.2.2 Eficiência
RNF04. O sistema deve responder a consultas online em menos de 10 segundos.
RNF05. O  sistema  deve  iniciar  a  impressão de  relatórios  solicitados  dentro  de  no  máximo  20 segundos após sua requisição.

## 2.2.2.3 Portabilidade
RNF06. O sistema deve ser executado em qualquer tipo de dispositivo, tanto móvel, quanto desktop. Com os requisitos mínimos já elencados acima.
RNF07. O sistema deve ser capaz de armazenar os dados em base de dados Oracle ou MySQL.

## 2.3 Classes de usuário e características
A especificação das classes e suas características podem ser encontradas no diagrama de classes na Figura 7 como mostraremos a seguir.

## 2.4 Ambiente Operacional
Este sistema será desenvolvido para uma versão Web.

## 2.5 Suposições e dependências
* O sistema não ocupará mais que 200 megabytes de disco
* O sistema não ocupará mais que 1 gigabyte de RAM
* Os servidores de aplicação e de firewall utilizarão o sistema operacional Linux
* O banco de dados será o SGBD PostgreSQL
* A versão do php deverá ser igual ou superior a 7

# 3. Diagramas
## 3.1 Diagrama de pacotes
![Diagrama de Pacotes](https://github.com/ecorreas/RPIV-Grupo1/blob/main/Imagens/pacotes.png)

## 3.2 Diagrama de Componentes
![Diagrama de Componentes](https://github.com/ecorreas/RPIV-Grupo1/blob/main/Imagens/componentes.png)

## 3.3 Diagrama de Implantação
![Diagrama de Implantação](https://github.com/ecorreas/RPIV-Grupo1/blob/main/Imagens/implanta%C3%A7%C3%A3o.jpeg)

## 3.4 Diagrama de Casos de Uso
![Diagrama de Casos de Uso](https://github.com/ecorreas/RPIV-Grupo1/blob/main/Imagens/casosdeuso.jpeg)

## 3.5 Diagrama de Atividades
![Diagrama de Atividades](https://github.com/ecorreas/RPIV-Grupo1/blob/main/Imagens/atividades.jpg)

## 3.6 Diagrama de Sequência
![Diagrama de Sequência](https://github.com/ecorreas/RPIV-Grupo1/blob/main/Imagens/sequencia.jpg)

## 3.7 Diagrama de Classes
![Diagrama de Classes](https://github.com/ecorreas/RPIV-Grupo1/blob/main/Imagens/classe.png)

# 4. Verificação
## 4.1 Verificação e Validação

# 5. Apêndice
## 5.1 Requisitos de Desempenho
Para a execução plena do sistema, é necessário um servidor com no mínimo:

| **Sistema operacional** | Windows * Server, Linux * ou qualquer sistema operacional que possa ser executado como um servidor Web, capaz de fornecer conteúdo HTML5, incluindo JSON. |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Processador**         | Processador com  2mb de cache e 2.4ghz de frequência                                                                                                      |
| **Armazenamento**       | 200mb disponíveis                                                                                                                                         |
| **Ram**                 | 1GB                                                                                                                                                       |

## 5.1.2 Requisitos de Desempenho do Usuário
| Browser              | Para o tour virtual com Flash, qualquer browser que suporte o Flash. Para tour virtual com HTML5, qualquer browser que suporte. |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------|
| CPU                  | Para PC, PII 800 ou superior; Para Mac OSX G3-400MHz ou superior                                                                |
| Ram                  | 1G ou superior, com 4G(recomendado)                                                                                             |
| Resolução de display | Resolução do display de 1024*768 ou superior; 256-cores ou superior                                                             |
| Windows              | Windows XP / Vista / 7 / 8/…                                                                                                    |
| Android              | Todos os dispositivos Android, com android 4.0 ou superior                                                                      |
| Mac                  | Macintosh OSX 10.5 / 10.6 / 10.7 / 10.8 ou superior                                                                             |
| iOS                  | Todos os dispositivos iOS com iOS 5.1 ou superior.(iPhone, iPad, iPod Touch)                                                    |
|                      | *Todos os dispositivos fazem-se necessários o uso de uma placa de rede.                                                         |

## 5.2 Requisitos de Proteção
Por se tratar de um ambiente em que podem se hospedar uma grande quantidade de pessoas, o quesito de segurança é muito importante, portanto há um módulo de segurança que garante a integridade física dos hóspedes bem como planos de contingência a incêndios.

## 5.3 Requisitos de Segurança
Para garantirmos segurança e confiabilidade, serão implantados servidores de replicação de bancos de dados bem como levaremos em conta as melhores práticas na área de segurança de software.

## 5.4 Software Quality Attributes
Deve existir um sistema local para administração de cada hotel, e um sistema global para o sistema de reservas e administração de toda a rede.

O site deve rodar nos principais navegadores do mercado, tais como Safari, Internet Explorer/Edge, Google Chrome e Firefox.

## 5.5 Regras de Negócio
**RN01.** O cliente poderá reservar ou cancelar a reserva pela web.
**RN02.** Os funcionários do hotel poderão realizar funções administrativas, tais como gerenciar a contabilidade do hotel, as contas a pagar, os recursos humanos e as folhas de pagamento.
**RN03.** Os clientes devem poder reservar quartos usando seus pontos de fidelidade, ou transferir esses pontos para outros programas de fidelidade.
**RN04.** O hotel deve possuir um restaurante, e frigobares em cada quarto.
**RN05.** Os  clientes  podem  pedir  e  para substituição  de  peças  como  travesseiros,  fronhas,  lençóis,  cobertores, toalhas, sabonetes, xampus, pasta e escovas de dentes, etc.
**RN06.** Os funcionários do hotel deverão poder realizar um pedido de manutenção para alguma das instalações do hotel.
**RN07.** Os clientes poderão contratar separadamente um serviço de passeio turístico.
**RN08.** Os clientes terão à sua disposição em seus quartos um sistema de entretenimento, que deve ser gerido conforme a idade dos hóspedes.

# 6. Outros Requisitos
Não se aplica.

# Apêndice A: Glossário
|     Termo     |       Significado       |
|:-------------:|:-----------------------:|
| RF            | Requisito Funcional     |
| RNF           | Requisito Não Funcional |
| RN            | Regra de Negócio        |
| Stakeholders  | Partes Interessadas     |
