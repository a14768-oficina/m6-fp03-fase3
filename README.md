# m6-fp03-fase3

# 🌐 Sistema de Gestão de Infraestrutura de Rede Escolar

Sistema web desenvolvido em PHP para gerir a infraestrutura de rede de uma escola — salas, equipamentos, técnicos e intervenções — com autenticação, estrutura modular e interface responsiva.

> **Projeto escolar — Módulo 6, Fase 3**

---

## 📸 Demo

🔗 [Ver site em produção](https://a14768-oficina.infinityfree.me/m6-fp03-fase3/)

**Credenciais de acesso:**
- Utilizador: `admin`
- Password: `admin123`

---

## 📁 Estrutura do Projeto

```
m6-fp03-fase3/
├── config/
│   └── ligacao.php          # Configuração e ligação à base de dados
├── pages/
│   ├── login.php            # Página de autenticação
│   ├── logout.php           # Terminar sessão
│   ├── salas.php            # Gestão de salas
│   ├── equipamentos.php     # Gestão de equipamentos
│   ├── tecnicos.php         # Gestão de técnicos
│   └── intervencoes.php     # Registo de intervenções
├── relatorio/
│   └── explicacao.txt       # Relatório de implementação
├── index.php                # Ficheiro principal (router + processamento POST)
├── style.css                # Estilos CSS
└── bd.sql                   # Script de criação da base de dados
```

---

## ✨ Funcionalidades

- 🔐 **Autenticação** — Login com credenciais fixas para proteger o acesso
- 🏛️ **Salas** — Adicionar e remover salas com nome e localização
- 💻 **Equipamentos** — Registar equipamentos com tipo, marca, modelo, IP e sala associada
- 👨‍💼 **Técnicos** — Gerir técnicos com nome, email e contacto
- 🔧 **Intervenções** — Registar intervenções com data, descrição, equipamento e técnico responsável
- ✅ **Validação de dados** — Verificação de campos obrigatórios e formatos
- 💬 **Mensagens de feedback** — Notificações de sucesso e erro após cada ação

---

## 🛠️ Tecnologias

| Tecnologia | Utilização |
|------------|-----------|
| PHP 7.4+ | Backend e lógica de negócio |
| MySQL / MariaDB | Base de dados relacional |
| HTML5 | Estrutura das páginas |
| CSS3 | Estilos e design responsivo |
| JavaScript | Confirmação antes de remover registos |

---

## 🗄️ Base de Dados

O ficheiro `bd.sql` cria automaticamente todas as tabelas e insere dados de exemplo.

**Tabelas:**

- `salas` — id_sala, nome_sala, localizacao, data_criacao
- `equipamentos` — id_equipamento, tipo, marca, modelo, endereco_ip, id_sala, data_criacao
- `tecnicos` — id_tecnico, nome, email, contacto, data_criacao
- `intervencoes` — id_intervencao, data_intervencao, descricao, id_equipamento, id_tecnico, data_criacao

**Dados de exemplo incluídos:** 10 salas, 15 equipamentos, 6 técnicos e 10 intervenções.

---

## 🚀 Instalação

### 1. Clonar o repositório
```bash
git clone https://github.com/teu-utilizador/m6-fp03-fase3.git
```

### 2. Configurar a base de dados
Cria uma base de dados MySQL e executa o script:
```bash
mysql -u root -p nome_da_base < bd.sql
```

### 3. Configurar as credenciais
Edita o ficheiro `config/ligacao.php` com os teus dados:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', 'a_tua_password');
define('DB_NAME', 'nome_da_base');
```

### 4. Iniciar o servidor local (opcional)
```bash
php -S localhost:8000
```

Acede a `http://localhost:8000` no navegador.

---

## 🔒 Segurança

- Proteção de todas as páginas com verificação de sessão
- Escape de strings com `real_escape_string()` para prevenir SQL Injection
- Validação de email com `filter_var()`
- Validação de tipos de dados (`intval` para IDs)
- Confirmação JavaScript antes de remover registos

---

## 📋 Tipos de Equipamentos Suportados

Router · Switch · Access Point (AP) · Firewall · Servidor · Impressora de Rede · Câmara IP · Telefone IP · Patch Panel · UPS · Modem · Conversor de Mídia · Outro

---

## 👨‍💻 Autor

Desenvolvido como projeto escolar no âmbito do Módulo 6 — Fase 3.
