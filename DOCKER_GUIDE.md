# Guia Docker - Aplicação Laravel

## Status Atual

✅ **Docker está rodando com sucesso!**

### Containers em execução:
- **laravel_app** (PHP-FPM 8.2 Alpine)
- **laravel_nginx** (Nginx Alpine)
- **laravel_db** (MySQL 8.0)

### Acesso à aplicação
🌐 **URL**: http://localhost:8000

---

## Comandos Úteis

### Iniciar/Parar Containers

```bash
# Iniciar containers
docker-compose up -d

# Parar containers (mantém dados)
docker-compose stop

# Parar e remover containers
docker-compose down

# Parar e remover tudo incluindo volumes
docker-compose down -v
```

### Logs

```bash
# Ver logs de todos containers
docker-compose logs -f

# Ver logs do app
docker-compose logs -f app

# Ver logs do nginx
docker-compose logs -f nginx

# Ver logs do banco de dados
docker-compose logs -f db
```

### Acessar Terminal dentro do Container

```bash
# Terminal do container PHP/Laravel
docker-compose exec app sh

# Executar comando único
docker-compose exec app php artisan --version
docker-compose exec app composer --version
```

### Comandos Laravel

```bash
# Rodar migrations
docker-compose exec app php artisan migrate

# Criar novo modelo com migração
docker-compose exec app php artisan make:model User -m

# Criar novo controller
docker-compose exec app php artisan make:controller UserController

# Criar factory
docker-compose exec app php artisan make:factory UserFactory

# Rodar tinker (REPL do Laravel)
docker-compose exec app php artisan tinker

# Limpar cache
docker-compose exec app php artisan cache:clear
docker-compose exec app php artisan config:clear
docker-compose exec app php artisan view:clear
```

### Composer

```bash
# Instalar dependências
docker-compose exec app composer install

# Atualizar dependências
docker-compose exec app composer update

# Exigir novo pacote
docker-compose exec app composer require nome-do-pacote

# Remover pacote
docker-compose exec app composer remove nome-do-pacote
```

### Banco de Dados

```bash
# Acessar MySQL CLI
docker-compose exec db mysql -uroot -plaravel laravel

# Executar migrations
docker-compose exec app php artisan migrate

# Rollback last migration
docker-compose exec app php artisan migrate:rollback

# Seed database
docker-compose exec app php artisan db:seed
```

---

## Estrutura do Projeto

```
laravel-docker-app/
├── Dockerfile           # Imagem PHP-FPM 8.2
├── docker-compose.yml   # Orquestração dos containers
├── nginx.conf          # Configuração do servidor web
├── .env                # Variáveis de ambiente
├── app/                # Código da aplicação
├── routes/             # Rotas da aplicação
├── config/             # Configurações
├── database/           # Migrations e seeds
├── resources/          # Views e assets
├── public/             # Arquivos públicos (index.php)
├── storage/            # Armazenamento de logs e cache
└── vendor/             # Dependências PHP (Composer)
```

---

## Configuração do Banco de Dados

**Conexão MySQL:**
- **Host**: `db` (dentro dos containers) ou `localhost` (local)
- **Port**: 3306
- **Database**: laravel
- **Username**: laravel
- **Password**: laravel
- **Root Password**: root

---

## Variáveis de Ambiente (.env)

```env
APP_NAME=Laravel
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=laravel
```

---

## Troubleshooting

### Erro: Port 8000 already in use
```bash
# Mudar porta no docker-compose.yml
# Alterar: "8000:80" para "8001:80"
docker-compose restart
```

### Erro: Permission denied (arquivo não salva)
```bash
# Arrumar permissões
docker-compose exec app chown -R www-data:www-data /app
```

### Banco de dados não conecta
```bash
# Reiniciar banco de dados
docker-compose restart db

# Rodar migrations novamente
docker-compose exec app php artisan migrate:fresh
```

### Composer fora da memória
```bash
# Aumentar memória
docker-compose exec app php -d memory_limit=512M composer install
```

---

## Performance

### Cache de Docker
```bash
# Limpar cache do Docker
docker system prune

# Remover imagens não usadas
docker image prune

# Remover volumes não usados
docker volume prune
```

---

## Desenvolvimento

### Hot Reload (Watch de arquivos)
Os arquivos estão em volume compartilhado (`./:/app`), então qualquer mudança é refletida imediatamente.

### Debugging com Xdebug
Configurar em `Dockerfile` se necessário (já está instalado no PHP).

---

## Deployment

Para produção:
1. Remover `APP_DEBUG=true` do `.env`
2. Usar `APP_ENV=production`
3. Executar: `php artisan config:cache`
4. Usar reverse proxy/LB na frente do Nginx
5. Configurar SSL/HTTPS

---

## Suporte

Para mais informações:
- [Documentação Laravel](https://laravel.com/docs)
- [Docker Compose](https://docs.docker.com/compose/)
- [PHP Alpine](https://hub.docker.com/_/php)
