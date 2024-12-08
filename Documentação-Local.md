# Para ambiente local basta ter o PHP na versão 8.2 ou acima, também precisa ter Redis e MySQL instalado na máquina

## Rodar o composer
*`composer install`*

## Gerar uma secret key
*`php artisan key:generate`*

## Rodar as migrations com as seeds
Se atentar ao .env DB_HOST precisa estar localhost (127.0.0.1) ao invés de rental-dvd-db
*`php artisan migrate:fresh --seed`*

## Rodar o projeto
*`php artisan serve`*
Serviço estará rodando na URL local: *`http://0.0.0.0:8000/`* ou *`http://localhost:8000`*

### Filas
Se atentar ao .env
REDIS_HOST precisa estar localhost (127.0.0.1) ao invés de rental-dvd-db
Após configurar o Redis, basta rodar o comando *`php artisan queue:work redis`*

### Scheduler / Cron
Para rodar os Jobs do Crontask basta rodar o comando
*`php artisan schedule:run`*
ou rodar o worker para lançar o cron task a cada minuto caso tenha um scheduler novo.
*`php artisan schedule:work`*