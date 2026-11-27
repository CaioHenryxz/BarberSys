# BarberSys — API de agendamentos

Backend para cadastro de usuários, consulta de serviços e agendamento de horários em uma barbearia. O painel administrativo consulta agendamentos e estatísticas. A autenticação utiliza Spring Security e JWT.

## Recursos da API

- `POST /api/usuarios/cadastrar`
- `POST /api/auth/login`
- `GET /api/servicos`
- `GET /api/agendamentos/meus`
- `GET /api/admin/estatisticas`

## Executar localmente

Use o JDK 21. Configure PostgreSQL para o banco `barbearia_leao_db` e ajuste as configurações locais de autenticação. As configurações ficam em [src/main/resources](src/main/resources).

No PowerShell, execute na raiz:

```powershell
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS, use `sh mvnw spring-boot:run`. Para hospedagem, planeje um serviço com runtime Java e configure a conexão com o banco no ambiente de destino.
