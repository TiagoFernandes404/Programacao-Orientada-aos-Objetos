#  DomusControl — Programação Orientada aos Objetos 2025/26

Trabalho prático da unidade curricular de **Programação Orientada aos Objetos** da **Universidade do Minho**, desenvolvido em Java.

O projeto consiste numa plataforma de **domótica inteligente** que permite gerir casas, divisões, dispositivos, utilizadores, automações, cenários e escalonamentos temporais. O sistema inclui ainda simulação de tempo, persistência de dados e estatísticas de utilização dos dispositivos.

---

##  Visão Geral

O objetivo do projeto é simular um ecossistema de casas inteligentes onde diferentes utilizadores podem controlar dispositivos, criar regras automáticas e monitorizar o estado das suas habitações.

Entre as funcionalidades disponíveis encontram-se:

* Gestão de utilizadores com diferentes níveis de permissão;
* Gestão de casas e divisões;
* Controlo de dispositivos inteligentes;
* Configuração de automações baseadas em condições;
* Criação de cenários reutilizáveis;
* Escalonamento de tarefas temporizadas;
* Simulação de tempo;
* Recolha de estatísticas de utilização;
* Persistência do estado da aplicação.

---

##  Arquitetura

O sistema segue uma arquitetura **Model–View–Controller (MVC)**:

```text
                 Java MVC
        ┌─────────────────────┐
        │        View         │
        │  Menus e Interface  │
        ├─────────────────────┤
        │     Controller      │
        │  Lógica de Negócio  │
        ├─────────────────────┤
        │        Model        │
        │ Entidades do Domínio│
        └─────────────────────┘
```

### Model

Responsável pela representação do domínio da aplicação.

| Componente     | Responsabilidade                |
| -------------- | ------------------------------- |
| `House`        | Gestão de casas                 |
| `Room`         | Gestão de divisões              |
| `User`         | Utilizadores do sistema         |
| `AdminUser`    | Utilizadores administradores    |
| `RegularUser`  | Utilizadores convidados         |
| `Device`       | Classe base para dispositivos   |
| `SmartLight`   | Iluminação inteligente          |
| `SmartSpeaker` | Colunas inteligentes            |
| `Relay`        | Dispositivos de comutação       |
| `Blinds`       | Estores inteligentes            |
| `GarageDoor`   | Portões automáticos             |
| `Sensor`       | Classe base para sensores       |
| `Automation`   | Regras automáticas              |
| `Schedule`     | Tarefas programadas             |
| `Scenario`     | Conjunto de ações reutilizáveis |

### Controllers

Responsáveis pela lógica da aplicação.

| Controlador             | Responsabilidade             |
| ----------------------- | ---------------------------- |
| `DomusController`       | Coordenação geral do sistema |
| `ControllerUsers`       | Gestão de utilizadores       |
| `ControllerHouses`      | Gestão de casas e divisões   |
| `ControllerDevices`     | Gestão de dispositivos       |
| `ControllerAutomations` | Gestão de automações         |
| `ControllerScenarios`   | Gestão de cenários           |
| `ControllerStatistics`  | Estatísticas                 |
| `ControllerTime`        | Simulação temporal           |

### View

Interface textual baseada em menus para interação com o utilizador.

---

## ⚙️ Funcionalidades Implementadas

* [x] Registo e autenticação de utilizadores
* [x] Gestão de casas e divisões
* [x] Gestão de dispositivos inteligentes
* [x] Suporte para sensores ambientais
* [x] Criação de automações condicionais
* [x] Criação de cenários personalizados
* [x] Escalonamento temporal de ações
* [x] Simulação de tempo
* [x] Estatísticas de utilização
* [x] Persistência de dados em ficheiro

---

## 🔌 Dispositivos Suportados

### Atuadores

* Smart Lights
* Smart Speakers
* Relays
* Blinds
* Garage Doors

### Sensores

* Light Sensors
* Temperature Sensors
* Rain Sensors

---

##  Automações e Cenários

O sistema permite definir regras automáticas para controlar dispositivos com base em condições observadas pelos sensores ou em eventos temporais.

Exemplos:

* Fechar estores quando começa a chover;
* Ligar iluminação quando a luminosidade é reduzida;
* Abrir portão em horários específicos;
* Executar múltiplas ações através de um cenário predefinido.

---

##  Estatísticas

O sistema disponibiliza métricas relacionadas com:

* Utilização de dispositivos;
* Ativações de automações;
* Execução de cenários;
* Estado global das habitações.

---

##  Persistência

O estado completo da aplicação pode ser guardado e recuperado através de serialização, permitindo continuar a utilização sem perder informação.

---

##  Estrutura do Projeto

```text
src/
├── controller/
├── model/
├── view/
├── exceptions/
└── utils/
```

---

##  Conceitos Aplicados

* Programação Orientada aos Objetos
* Encapsulamento
* Herança
* Polimorfismo
* Interfaces
* Padrão MVC
* Serialização
* Gestão de coleções Java
* Separação de responsabilidades

---

##  Contexto Académico

| Campo              | Informação                             |
| ------------------ | -------------------------------------- |
| Unidade Curricular | Programação Orientada aos Objetos      |
| Curso              | Licenciatura em Ciências da Computação |
| Instituição        | Universidade do Minho                  |
| Ano Letivo         | 2025/26                                |

---

