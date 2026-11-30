# 🎢 Park Adventure

Sistema de gestão para parque temático/aquático desenvolvido em **JavaFX** como trabalho da disciplina de Programação Orientada a Objetos da **UFRPE** (Universidade Federal Rural de Pernambuco).

O aplicativo controla atrações, visitantes, emissão de ingressos, filas virtuais, pagamentos, escalas de operadores e emissão de relatórios, com precificação dinâmica baseada em feriados nacionais consultados via API pública.

---

## Integrantes do grupo park adventure
* Caue Marques e Silva - caue.marques@ufrpe.br
* Edivan José da Silva Júnior - edivan.jose@ufrpe.br
* Humberto Severino do Nascimento Neto - humberto.neto@ufrpe.br
* João Victor Maciel Gomes da Silva - joaovictormaciell43@gmail.com
* Victor Mendes Ferreira de Lima - victormendes6767@gmail.com

---

## 📖 Descrição

O **Park Adventure** é um sistema desktop para gestão completa de um parque temático ou aquático. Ele permite:

- Cadastrar e gerenciar atrações de três tipos (Radical, Aquática e Infantil), cada uma com capacidade, restrições de altura e idade, e operadores responsáveis.
- Cadastrar visitantes e emitir ingressos dos tipos **Diária** e **Passe Anual**, com controle de validade.
- Controlar o acesso às atrações por meio de uma **fila virtual**, respeitando capacidade simultânea e restrições individuais.
- Aplicar **precificação dinâmica**: acréscimo percentual no ingresso Diária em datas de feriado nacional, consultados em tempo real via **BrasilAPI**.
- Gerenciar pagamentos via Pix, cartão de crédito e boleto.
- Gerar relatórios de atrações mais acessadas e receita de ingressos por mês (destacando feriados), exportáveis em CSV.
- Planejar e visualizar escalas de trabalho de operadores para os próximos feriados.
- Gerar uma página HTML estática com o calendário de feriados e dias de maior movimento previsto.

O sistema persiste os dados localmente e carrega automaticamente as atrações e operadores padrão na primeira execução.

---

## 🚀 Funcionalidades

### Atrações
- Cadastro de atrações com nome, capacidade simultânea, altura mínima e idade mínima.
- Herança para tipos de atração: **Radical**, **Aquática** e **Infantil** (esta com limites máximos de altura e idade).
- Vinculação de um ou mais operadores responsáveis a cada atração.
- Consulta de ocupação em tempo real comparada com a capacidade máxima.
- Liberação de vaga quando o visitante finaliza o uso da atração.

### Visitantes e Ingressos
- Cadastro de visitantes (nome, data de nascimento, altura, CPF).
- Emissão de ingressos do tipo **Diária** ou **Passe Anual**, com data de validade.
- Consulta da quantidade de ingressos emitidos para uma data específica.
- Controle de uso do Passe Anual (máximo de 1 entrada por mês, em dia escolhido pelo visitante).
- Bloqueio de emissão de ingresso Diária além da capacidade total diária do parque.

### Precificação Dinâmica (Feriados)
- Consulta de feriados nacionais do ano vigente via **BrasilAPI** (pública, sem chave).
- Aplicação automática de acréscimo percentual configurável no preço do ingresso Diária em feriados.
- Aviso visual na tela de emissão de ingresso quando a data escolhida é feriado.
- Listagem de operadores escalados para os próximos feriados nacionais.

### Controle de Acesso (Fila Virtual)
- Registro de acesso de visitante a atração, vinculando ingresso e atração.
- Bloqueio de acesso a atração Radical quando a altura do visitante for inferior ao mínimo.
- Bloqueio de acesso quando a idade (calculada pela data de nascimento) for inferior à idade mínima.
- Bloqueio de acesso a atração já lotada (capacidade máxima atingida).
- Validação de validade do ingresso antes de autorizar qualquer acesso.
- Exigência de ao menos um operador responsável vinculado antes de abrir a atração ao público.
### Pagamentos
- Pagamento via **Pix**, **cartão de crédito** e **boleto**.
- Geração de QR Code para pagamento Pix.
- Tela de confirmação de pagamento e redirecionamento.

### Operadores e Escalas
- Cadastro de operadores com cargo e credenciais de acesso.
- Geração automática de escala de trabalho para os próximos dias.
- Visualização da escala pessoal por cada operador.
- Perfis diferenciados: visitante, operador e administrador.

### Relatórios
- Relatório de atrações mais acessadas por período, exportável em **CSV**.
- Relatório de receita de ingressos por mês, destacando dias de feriado.
- Geração de página HTML estática com calendário de feriados e dias de maior movimento, aberta automaticamente no navegador.

### Autenticação e Perfis
- Telas de login para visitante, operador e administrador.
- Tela de criação de conta.
- Perfis diferenciados: visitante, operador e admin.

---

## ✅ Requisitos Funcionais

| ID | Requisito |
|----|-----------|
| REQ01 | Cadastrar atrações (nome, capacidade simultânea máxima, altura mínima em cm, idade mínima) |
| REQ02 | Implementar herança para tipos de atração: Radical, Aquática e Infantil |
| REQ03 | Vincular operadores responsáveis a cada atração |
| REQ04 | Cadastrar visitantes (nome, data de nascimento, altura em cm) |
| REQ05 | Emitir ingresso para um visitante, com tipo (Diária ou Passe Anual) e data de validade |
| REQ06 | Consultar quantidade de ingressos emitidos para uma determinada data |
| REQ07 | Consultar feriados nacionais do ano vigente via API pública **BrasilAPI** |
| REQ08 | Aplicar acréscimo percentual configurável no preço do ingresso Diária em feriados |
| REQ09 | Exibir aviso visual na emissão de ingresso quando a data for feriado |
| REQ10 | Registrar acesso de visitante a atração (fila virtual), vinculando ingresso e atração |
| REQ11 | Consultar ocupação atual (tempo real) de uma atração, comparando com capacidade máxima |
| REQ12 | Liberar vaga na atração quando o visitante finaliza o uso |
| REQ13 | Relatório de atrações mais acessadas por período, exportável em CSV |
| REQ14 | Relatório de receita de ingressos por mês, destacando dias de feriado |
| REQ15 | Listar operadores escalados para os próximos feriados nacionais (via API) |
| REQ16 | Bloquear acesso a atração Radical quando altura do visitante for inferior ao mínimo |
| REQ17 | Impedir acesso quando a idade do visitante for inferior à idade mínima da atração |
| REQ18 | Não permitir registro de acesso a atração já em capacidade máxima simultânea |
| REQ19 | Bloquear emissão de ingresso Diária além da capacidade total diária do parque |
| REQ20 | Validar que o ingresso esteja dentro da validade antes de autorizar acesso |
| REQ21 | Garantir que toda atração tenha ao menos um operador responsável antes de ser aberta |

---
## 🛠️ Tecnologias e Bibliotecas

- **Java 21**
- **JavaFX 21.0.6** (controls, fxml) — interface gráfica desktop
- **Maven** — gerenciamento de dependências e build
- **ControlsFX 11.2.1** — componentes adicionais de UI
- **BootstrapFX 0.4.0** — estilos visuais
- **FormsFX 11.6.0** — formulários vinculados a modelo
- **ZXing 3.5.3** — geração de QR Code (pagamento Pix)
- **Jackson 2.17.2** — serialização JSON (feriados da API)
- **JUnit 5 (Jupiter)** — testes unitários
- **BrasilAPI** — consulta de feriados nacionais (pública, sem chave)
- **Java Platform Module System (JPMS)** — modularização da aplicação

---

## 🏗️ Arquitetura

O código segue uma organização por camadas sob o pacote `com.ufrpe.parkadventure`:

| Pacote | Responsabilidade |
|--------|------------------|
| `model.atracao` | Domínio de atrações (Atracao, Radical, Aquatico, Infantil, FilaVirtual, Reserva, restrições) |
| `model.ingresso` | Domínio de ingressos (Ingresso, TipoIngresso) |
| `model.pessoa` | Domínio de pessoas (Pessoa, Visitante, Operador, PeriodoTrabalho) |
| `model.api` | Integração com APIs externas (Feriados via BrasilAPI) |
| `repository` | Persistência e repositórios (RepositorioAtracao, RepositorioVisitante, RepositorioIngresso, Persistencia, Relatorios) |
| `app` | Classes de suporte da aplicação (Sessao, Contexto, TurnoDoOperador, PedidoAtual, etc.) |
| `controller` | Controladores de negócio (relatórios, carregador de feriados, etc.) |
| `view` | Controladores de telas JavaFX (login, cadastros, pagamentos, relatórios, escalas, etc.) |
| `view.controles` | Utilitários de visão (gerador de calendário HTML, dados de exemplo, formatação) |

A classe `ParkAdventure` é o ponto de entrada (extends `javafx.application.Application`) e gerencia a navegação entre telas FXML, histórico de navegação e inicialização da aplicação.

---

## 📁 Estrutura de Pastas

```
park-adventure-ip2/
├── src/
│   └── main/java/com/ufrpe/parkadventure/
│       ├── ParkAdventure.java          # Classe principal (JavaFX Application)
│       ├── Launcher.java
│       ├── app/                        # Sessão, contexto, turno, pedido atual, etc.
│       ├── controller/                 # Controladores de negócio e relatórios
│       ├── model/                      # Modelo de domínio (atracao, ingresso, pessoa, api)
│       ├── repository/                 # Persistência e repositórios
│       └── view/                       # Telas JavaFX e controles visuais
└── module-info.java                    # Declaração de módulo Java
├── diagramas/
│   ├── diagrama_classes.png            # Diagrama de classes UML
│   └── modelo_navegacao.png            # Fluxo de navegação entre telas
├── dados/
│   └── prefs.txt                       # Preferências persistentes
├── pom.xml                             # Configuração Maven
├── mvnw / mvnw.cmd                     # Maven Wrapper
├── LICENSE
└── README.md
```

---

## ▶️ Como Executar

### Pré-requisitos

- **JDK 21** instalado
- Conexão com internet (para consulta de feriados via BrasilAPI e download de dependências na primeira build)

### Execução via Maven Wrapper

A partir da raiz do projeto (`park-adventure-ip2/`):

```bash
# Linux / macOS
./mvnw javafx:run

# Windows
.\mvnw.cmd javafx:run
```

Ou, se tiver o Maven instalado diretamente:

```bash
mvn javafx:run
```

A aplicação será iniciada maximizada, exibindo o **Tela Menu** como ponto de partida. Os dados são carregados automaticamente do arquivo de persistência; na primeira execução, atrações e operadores padrão são criados.

---

## 📊 Diagramas

A pasta `diagramas/` contém:

- **diagrama_classes.png** — Diagrama de classes UML com os relacionamentos entre atrações, visitantes, ingressos, operadores e filas.
- **modelo_navegacao.png** — Fluxo de navegação entre as telas da aplicação.

---

## 📄 Licença

Este projeto está sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.

---

> Desenvolvido por estudantes da UFRPE — Universidade Federal Rural de Pernambuco.

---