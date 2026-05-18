# PortalTV - Sistema de Gerenciamento

Bem-vindo ao **PortalTV**! Um sistema desenvolvido com Laravel 12, Filament e MySQL para gerenciamento e administração.

---

## 📋 Requisitos do Sistema

Antes de começar, certifique-se de ter instalado:

- **PHP 8.2** ou superior
- **Composer** (gerenciador de dependências PHP)
- **MySQL 8.0** ou superior
- **Node.js** (para compilar assets)
- **npm** ou **yarn** (gerenciador de pacotes JavaScript)

---

## 🚀 Instalação

### 1. Descompactar o Arquivo

Descompacte o arquivo `portaltv.zip` no diretório desejado:

```bash
unzip portaltv.zip
cd portaltv
```

### 2. Instalar Dependências PHP

Instale as dependências usando Composer:

```bash
composer install
```

### 3. Instalar Dependências JavaScript

Instale as dependências do Node.js:

```bash
npm install
```

### 4. Configurar Arquivo de Ambiente

Copie o arquivo `.env.example` para `.env`:

```bash
cp .env.example .env
```

Edite o arquivo `.env` e configure as variáveis necessárias, especialmente:

```env
APP_NAME=PortalTV
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost

# Configuração do Banco de Dados MySQL
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=portaltv
DB_USERNAME=root
DB_PASSWORD=sua_senha_aqui
```

### 5. Gerar Chave da Aplicação

Generate a new application key:

```bash
php artisan key:generate
```

---

## 🗄️ Banco de Dados

### Criar o Banco de Dados

Acesse o MySQL e crie o banco de dados:

```bash
mysql -u root -p
```

No prompt do MySQL, execute:

```sql
CREATE DATABASE portaltv CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;
```

Ou, execute diretamente via terminal:

```bash
mysql -u root -p -e "CREATE DATABASE portaltv CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### Executar Migrações

Após configurar o banco de dados no `.env`, execute as migrações:

```bash
php artisan migrate
```

#### Migrações Adicionais

- **Reverter última migração:**
  ```bash
  php artisan migrate:rollback
  ```

- **Reverter todas as migrações:**
  ```bash
  php artisan migrate:reset
  ```

- **Limpar e executar todas as migrações (Fresh):**
  ```bash
  php artisan migrate:fresh
  ```

- **Executar migrações com seeding (popular dados de exemplo):**
  ```bash
  php artisan migrate:fresh --seed
  ```

---

## 👤 Criar Credencial de Administrador

### Método 1: Usando Tinker (Recomendado)

Acesse o Tinker (shell interativo do Laravel):

```bash
php artisan tinker
```

Execute os comandos para criar um usuário administrador:

```php
$user = App\Models\User::create([
    'name' => 'Administrador',
    'email' => 'admin@portaltv.com',
    'password' => bcrypt('senha_segura_123'),
    'is_admin' => true,
]);
```

Após confirmar, saia do Tinker:

```php
exit
```

### Método 2: Usando Comando Personalizado

Se existir um comando dedicado para criar administrador:

```bash
php artisan make:admin --name="Administrador" --email="admin@portaltv.com" --password="senha_segura_123"
```

### Método 3: Usar Seeder

Edite o seeder `DatabaseSeeder.php` ou crie um novo seeder:

```php
php artisan make:seeder AdminUserSeeder
```

No arquivo criado (`database/seeders/AdminUserSeeder.php`), adicione:

```php
<?php

namespace Database\Seeders;

use App\Models\User;
use Illuminate\Database\Seeder;

class AdminUserSeeder extends Seeder
{
    public function run()
    {
        User::create([
            'name' => 'Administrador',
            'email' => 'admin@portaltv.com',
            'password' => bcrypt('senha_segura_123'),
            'is_admin' => true,
        ]);
    }
}
```

Depois execute:

```bash
php artisan db:seed --class=AdminUserSeeder
```

### Método 4: SQL Direto

Conecte ao MySQL e execute:

```sql
INSERT INTO users (name, email, password, is_admin, created_at, updated_at)
VALUES (
    'Administrador',
    'admin@portaltv.com',
    '$2y$12$...', -- hash bcrypt da sua senha
    1,
    NOW(),
    NOW()
);
```

Para gerar o hash bcrypt, use:

```bash
php artisan tinker
bcrypt('sua_senha_aqui')
```

---

## ▶️ Executar o Sistema

### Modo Desenvolvimento Completo

Execute tudo simultaneamente (servidor, fila, vite):

```bash
composer run dev
```

Isso inicia:
- Servidor PHP em `http://localhost:8000`
- Listener de fila (jobs em background)
- Vite para compilação de assets

### Apenas o Servidor

```bash
php artisan serve
```

Acesse: `http://localhost:8000`

### Compilar Assets

Para desenvolvimento (com hot reload):

```bash
npm run dev
```

Para produção (minificado):

```bash
npm run build
```

### Fila de Jobs

Em outro terminal, execute o listener de fila:

```bash
php artisan queue:listen --tries=1
```

### Agendador de Tarefas

Em outro terminal, execute o scheduler:

```bash
php artisan schedule:work
```

---

## 🔧 Comandos Úteis

### Cache e Limpeza

```bash
# Limpar cache de aplicação
php artisan cache:clear

# Limpar cache de view
php artisan view:clear

# Limpar cache de rota
php artisan route:clear

# Limpar todos os caches
php artisan optimize:clear
```

### Testes

```bash
# Executar testes
php artisan test

# Executar testes com cobertura
php artisan test --coverage
```

### Formatação de Código

```bash
# Formatar código com Pint
composer run pint
```

### IDE Helper

```bash
# Gerar IDE helpers para autocomplete
composer run ide-helper
```

---

## 📁 Estrutura de Diretórios

```
portaltv/
├── app/                      # Código da aplicação
│   ├── Models/              # Modelos Eloquent
│   ├── Http/                # Controllers, Requests, Middleware
│   ├── Filament/            # Recursos do Filament
│   └── Jobs/                # Jobs em background
├── config/                   # Arquivos de configuração
├── database/
│   ├── migrations/          # Migrações MySQL
│   ├── seeders/             # Seeders para dados iniciais
│   └── factories/           # Factories para testes
├── resources/
│   ├── views/               # Templates Blade
│   └── css/                 # Estilos CSS
├── routes/                  # Definição de rotas
├── storage/                 # Arquivos armazenados
├── tests/                   # Testes automatizados
├── .env.example             # Exemplo de configuração
├── composer.json            # Dependências PHP
├── package.json             # Dependências Node.js
└── README.md                # Este arquivo
```

---

## 🛠️ Troubleshooting

### Erro: "Class 'Database' not found"
```bash
composer dump-autoload
```

### Erro: "No application encryption key"
```bash
php artisan key:generate
```

### Erro de permissão em `storage/` ou `bootstrap/cache/`
```bash
chmod -R 775 storage bootstrap/cache
```

### Erro ao conectar ao banco de dados
- Verifique se MySQL está rodando
- Confirme credenciais em `.env`
- Certifique-se que o banco de dados foi criado

### Limpar tudo e recomeçar
```bash
php artisan migrate:fresh --seed
rm -rf node_modules
npm install
composer install
```

---

## 📞 Suporte

Para dúvidas ou problemas, consulte:
- [Documentação Laravel](https://laravel.com/docs)
- [Documentação Filament](https://filamentphp.com)
- Abra uma issue no repositório

---

## 📄 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo LICENSE para mais detalhes.

---

**Versão:** 1.0.0  
**Data de Atualização:** 2026-05-18
