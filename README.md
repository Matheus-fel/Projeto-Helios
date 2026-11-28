# WebServer - Docker (Nginx + PHP-FPM + MySQL)

## Arquitetura

- **Nginx** → Servidor web (porta 8050)
- **PHP-FPM** → Processamento PHP (8.2)
- **MySQL 8.0** → Banco de dados
- **phpMyAdmin** → Interface web (porta 8051)
- **Mongo express** → Interface web (porta 8052)

Link para o [Diagrama de redes do docker](https://drive.google.com/file/d/1NvmEF4hLQMWwdvzO_TSISjyE5SM3O_3L/view?usp=sharing)

## Link para Download da Inteligência Artificial
[Helios-AI](https://huggingface.co/Edmurk/Helios/tree/main)

## Redes Docker (Isolamento)

- **`frontend_net`** → Rede pública (exposta externamente)
  - Contém: Nginx
- **`backend_net`** → Rede interna (isolada - `internal: true`)
  - Contém: PHP-FPM, MySQL, phpMyAdmin

**Benefício**: O MySQL e o PHP só são acessíveis através do Nginx. Não exposto diretamente para fora.

## Volumes Persistentes (Simulação NFS)

- `mysql_data` → Persistência do banco de dados (equivalente a um volume montado via NFS)
- `./initdb` → Scripts SQL de inicialização (executados apenas na primeira vez)

## Como Executar

```bash
# 1. Entre na pasta Server
cd Server

# 2. Subir os containers
docker compose up --build -d

# 3. Ver logs
docker compose logs -f nginx

# 4. Ver redes
docker network ls
docker network inspect backend_net

# 5. Instalação do autoload
docker exec -it -w /var/www/html/public php_server composer install
```

## Redes Docker - Isolamento

| Rede         | Tipo   | Internal | Containers             | Finalidade                     |
|--------------|--------|----------|------------------------|--------------------------------|
| rede_externa | bridge | false    | nginx                  | Exposição externa (porta 8050) |
| rede_interna | bridge | true     | php, mysql, phpmyadmin | Isolamento interno de banco    |

**Benefício do isolamento**: O banco de dados MySQL fica inacessível diretamente da máquina host ou da internet, só sendo acessível via Nginx → PHP.

---

## Autenticação, Permissões (RBAC) e Governança

A API utiliza autenticação stateless via **JSON Web Token (`Authorization: Bearer <token>`)** com três perfis hierárquicos:

- **`admin`**: Acesso global; cadastra e lista empresas parceiras, gerencia todos os usuários e promove/altera níveis de acesso.
- **`gerente`**: Gerencia a própria equipe (`empresa_id`), realiza onboarding direto de colaboradores (`operador`) e define/edita os cargos oficiais (`cargo_funcao`) dos integrantes da sua empresa.
- **`operador`**: Acessa o chat técnico com a Helios IA, gerencia suas próprias conversas, edita seus dados pessoais básicos e altera sua senha. Não possui permissão para alterar `cargo_funcao` ou `nivel_acesso` (bloqueado na interface e na API com HTTP `403`).

---

## Endpoints da API (`http://localhost:8050`)

### Usuários & Autenticação

| Método | Endpoint | Autenticação / Perfil | Descrição |
|--------|----------|-----------------------|-----------|
| `POST` | `/usuarios/login` | Pública | Autentica o usuário (`email`, `senha`) e retorna dados + token JWT. |
| `POST` | `/usuarios` | Pública (`codigo_acesso`) ou `gerente` | Auto-registro público via código de convite (com auto-login JWT) ou onboarding direto de operador pelo gerente. |
| `POST` / `PUT` | `/usuarios/alterar-senha` | Autenticado (JWT) | Valida a senha atual e atualiza a senha do usuário autenticado. |
| `GET` | `/usuarios` | Autenticado (JWT) | Lista os usuários cadastrados (com vínculo corporativo). |
| `GET` | `/usuarios/{id}` | Autenticado (JWT) | Retorna os dados de um usuário específico. |
| `GET` | `/usuarios/{id}/historico` | Autenticado (JWT) | Lista o histórico técnico de interações do usuário (`?limit=20`). |
| `PUT` | `/usuarios` ou `/usuarios/{id}` | Autenticado (JWT) | Atualiza dados cadastrais, cargo/função (restrito a `gerente`/`admin`) ou nível de acesso (`admin`). |
| `DELETE` | `/usuarios` ou `/usuarios/{id}` | Autenticado (JWT) | Remove um usuário do sistema. |

### Empresas

| Método | Endpoint | Autenticação / Perfil | Descrição |
|--------|----------|-----------------------|-----------|
| `GET` | `/empresas` | Autenticado (JWT) | Lista todas as empresas parceiras cadastradas. |
| `POST` | `/empresas` | `admin` | Cadastra nova empresa (`nome_comercial`, `razao_social`, `cnpj`, `telefone`, `email_contato`, `cidade`, `uf`, `codigo_acesso`). |

### Assistente IA, Conversas & Histórico

| Método | Endpoint | Autenticação / Perfil | Descrição |
|--------|----------|-----------------------|-----------|
| `POST` | `/chat` | Autenticado (JWT) | Envia uma pergunta técnica (`pergunta`, `conversa_id`) para a Helios IA e persiste a interação. |
| `GET` | `/conversas` | Autenticado (JWT) | Lista as conversas do usuário (`?usuario_id=...&q=...`). |
| `GET` | `/conversas/{id}/mensagens` | Autenticado (JWT) | Retorna todas as perguntas e respostas de uma conversa específica. |
| `DELETE` | `/conversas/{id}` | Autenticado (JWT) | Exclui permanentemente uma conversa e suas mensagens. |
| `GET` | `/historico` | Autenticado (JWT) | Lista os registros gerais do histórico técnico. |
| `POST` | `/historico` | Autenticado (JWT) | Insere manualmente um registro de consulta técnica no histórico. |
| `GET` | `/historico/{id}` | Autenticado (JWT) | Consulta um registro específico do histórico. |
| `DELETE` | `/historico/{id}` | Autenticado (JWT) | Remove um registro do histórico. |

---

## Testes via Postman

1. Importe os arquivos `Helios API.postman_collection.json` (Schema v2.1) e `Helios - Local.postman_environment.json` no Postman.
2. Selecione o ambiente **Helios - Local** no canto superior direito.
3. Execute **Usuarios → Login Admin** (ou **Login Gerente** / **Login Operador**) para preencher automaticamente `{{token}}` e `{{usuario_id}}`.
4. Execute as demais pastas (**Usuarios**, **Empresas**, **Chat**, **Conversas** e **Historico**) para validar os fluxos e regras de permissão.
