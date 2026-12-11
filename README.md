# SEFAZ Gateway — API Management Frontend

Aplicação front-end desenvolvida em **Angular** para gerenciamento e monitoramento de APIs e rotas de Gateway, integrada a um ambiente simulado com **MockServer** e orquestrada via **Docker Compose**.

---

## 1. Pré-requisitos

### Para execução via Docker (Recomendado)
* **Docker Engine** (versão 20.10 ou superior) instalado e em execução
* **Docker Compose** (v2 ou superior)
* Portas locais **`4200`** e **`1080`** livres na máquina

### Para execução local sem Docker (Modo Desenvolvimento)
* **Node.js** (versão 20 LTS ou 22 LTS, compatível com Angular 21)
* **npm** (`11.17.0` ou superior)
* **Angular CLI** (`21.2.21` — instalado localmente nas dependências do projeto)

---

## 2. Tecnologias Utilizadas

* **Front-end:** Angular `^21.2.0`, TypeScript `~5.9.2`, RxJS `~7.8.0`
* **Servidor Web (Container):** Nginx
* **Simulação de API:** MockServer `5.15.0`
* **Containerização:** Docker & Docker Compose
* **Testes e Formatação:** Vitest `^4.0.8`, Prettier `^3.8.1`

---

## 3. Estrutura do Repositório

```text
api-management-front-gateway-11-2026-2-main/
├── docker-compose.yml              # Orquestração dos serviços (Frontend + MockServer)
├── README.md                       # Documentação de implantação e execução
├── sefaz-gateway-frontend/         # Código-fonte da aplicação Angular
│   ├── Dockerfile                  # Instruções de build do front-end e servidor Nginx
│   ├── nginx.conf                  # Configuração de rotas e servidor web
│   ├── package.json                # Dependências e scripts do projeto
│   └── src/                        # Componentes, serviços e módulos Angular
├── gateway-sefaz-mockserver/       # Arquivos de configuração do MockServer
│   └── config/
│       └── initializerJson.json    # Rotas, requisições e respostas simuladas da API
└── mockserver-image/               # Recursos auxiliares de imagem do MockServer
