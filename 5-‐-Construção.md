### Tecnologias Utilizadas
- **C#:**
Linguagem principal, escolhida por sua robustez e sintaxe clara.
- **ASP.NET Core 8.0:**
Framework para criação de APIs RESTful modernas e eficientes.
- **Swagger:**
Ferramenta para documentação interativa e validação de endpoints.
- **Banco de Dados em Memória:**
Usado para testes e prototipagem com EF Core.

## Diagrama de projeto

![diagramaDeProjeto](https://github.com/user-attachments/assets/7f3bd476-526e-4b65-93dd-98b000ec3109)

##  Diagrama de classes

### CONTROLLER LAYER

```mermaid
classDiagram
    ClienteController --> IClienteService
    DestinoController --> IDestinoService
    ReservaController --> IReservaService
    ViagemController --> IViagemService
    RelatorioController --> IReportService
    IClienteService --> IClienteRepository
    IDestinoService --> IGenericRepository
    IReservaService --> IGenericRepository
    IViagemService --> IGenericRepository
    ClienteController ..> ClienteDTO : uses
    ClienteController ..> ClienteCreateDTO : uses
    ClienteController ..> ClienteUpdateDTO : uses
    DestinoController ..> DestinoDTO : uses
    DestinoController ..> DestinoCreateDTO : uses
    ReservaController ..> ReservaDTO : uses
    ReservaController ..> ReservaCreateDTO : uses
    ViagemController ..> ViagemDTO : uses
    ClienteDTO --> Cliente : maps to
    ClienteCreateDTO --> Cliente : maps to
    ClienteUpdateDTO --> Cliente : maps to
    DestinoDTO --> Destino : maps to
    DestinoCreateDTO --> Destino : maps to
    ReservaDTO --> Reserva : maps to
    ReservaCreateDTO --> Reserva : maps to
    ViagemDTO --> Viagem : maps to

    class ClienteController {
        - IClienteService _clienteService
        + GetAll() Task<ActionResult<IEnumerable<ClienteDTO>>>
        + GetById(int) Task<ActionResult<ClienteDTO>>
        + Create(ClienteCreateDTO) Task<ActionResult>
        + Update(int, ClienteUpdateDTO) Task<ActionResult>
        + Delete(int) Task<ActionResult>
    }

    class DestinoController {
        - IDestinoService _destinoService
        + GetAll() Task<ActionResult<IEnumerable<DestinoDTO>>>
        + GetById(int) Task<ActionResult<DestinoDTO>>
        + Create(Destino) Task<ActionResult>
        + Update(int, DestinoDTO) Task<ActionResult>
        + Delete(int) Task<ActionResult>
    }

    class ReservaController {
        - IReservaService _reservaService
        + GetAll() Task<ActionResult<IEnumerable<ReservaDTO>>>
        + GetById(int) Task<ActionResult<ReservaDTO>>
        + Create([FromBody] ReservaCreateDTO) Task<ActionResult>
        + Update(int, ReservaDTO) Task<ActionResult>
        + Delete(int) Task<ActionResult>
    }

    class ViagemController {
        - IViagemService _viagemService
        + GetAll() Task<ActionResult<IEnumerable<ViagemDTO>>>
        + GetById(int) Task<ActionResult<ViagemDTO>>
        + Update(int, ViagemDTO) Task<ActionResult>
        + Delete(int) Task<ActionResult>
    }

    class RelatorioController {
        - IReportService _reportService
        + GetReservasPorPeriodo() IActionResult
        + GetDestinosMaisProcurados() IActionResult
        + GetClientesFrequentes() IActionResult
        + GetReceitaPorViagem() IActionResult
    }

    class IClienteService {
        <<interface>>
        + GetAll() Task<IEnumerable<ClienteDTO>>
        + GetById(int) Task<ClienteDTO>
        + Create(ClienteCreateDTO) Task
        + Update(int, ClienteUpdateDTO) Task
        + Delete(int) Task
    }

    class IDestinoService {
        <<interface>>
        + GetAll() Task<IEnumerable<DestinoDTO>>
        + GetById(int) Task<DestinoDTO>
        + Create(DestinoCreateDTO) Task
        + Update(int, DestinoDTO) Task
        + Delete(int) Task
    }

    class IReservaService {
        <<interface>>
        + GetAll() Task<IEnumerable<ReservaDTO>>
        + GetById(int) Task<ReservaDTO>
        + Create(ReservaCreateDTO) Task
        + Update(int, ReservaDTO) Task
        + Delete(int) Task
    }

    class IViagemService {
        <<interface>>
        + GetAll() Task<IEnumerable<ViagemDTO>>
        + GetById(int) Task<ViagemDTO>
        + Update(int, ViagemDTO) Task
        + Delete(int) Task
    }

    class IReportService {
        <<interface>>
        + ObterReservasPorPeriodo() Task<IEnumerable<string>>
        + ObterDestinosMaisProcurados() Task<IEnumerable<string>>
        + ObterClientesFrequentes() Task<IEnumerable<string>>
        + ObterReceitaPorViagem() Task<IEnumerable<string>>
    }

    class ClienteDTO {
        + int ClienteId
        + string Nome
        + string Email
        + string Telefone
        + string Cpf
        + ICollection<ReservaDTO> Reservas
    }

    class ClienteCreateDTO {
        + string Nome
        + string Email
        + string Telefone
        + string Cpf
    }

    class ClienteUpdateDTO {
        + string Nome
        + string Email
        + string Telefone
        + string Cpf
    }

    class DestinoDTO {
        + string Localizacao
        + string Pais
        + decimal PrecoPorDia
    }

    class DestinoCreateDTO {
        + string Localizacao
        + string Pais
        + decimal PrecoPorDia
    }

    class ReservaCreateDTO {
        + int ClienteId
        + DateTime DataReserva
        + string StatusPagamento
        + string MetodoPagamento
    }

    class ReservaDTO {
        + int ReservaId
        + int ClienteId
        + int ViagemId
        + DateTime DataReserva
        + string StatusPagamento
        + string MetodoPagamento
        + decimal CustoTotal
        + ViagemDTO Viagem
    }

    class ViagemDTO {
        + int ViagemId
        + int DestinoId
        + DateTime DataPartida
        + DateTime DataRetorno
        + string Status
    }
```

### MODEL LAYER

```mermaid
classDiagram
    Cliente"1" -- "*" Reserva
    Reserva"*" -- "1" Viagem
    Cliente"1" -- "*" Viagem
    Destino"1" -- "*" Viagem
    AppDbContext --> Cliente
    AppDbContext --> Destino
    AppDbContext --> Reserva
    AppDbContext --> Viagem

    class Cliente{
        +int ClienteId
        +string Nome
        +string Email
        +string Telefone
        +string Cpf
        +ICollection<Reserva> Reservas
    }

    class Destino{
        +int DestinoId
        +string Localizacao
        +string Pais
        +decimal PrecoPorDia
    }

    class Reserva{
        +int ReservaId
        +int ClienteId
        +int ViagemId
        +DateTime DataReserva
        +string StatusPagamento
        +string MetodoPagamento
        +decimal CustoTotal
        +Ciente Cliente
        +Viagem Viagem
        +int DuracaoDias
    }

    class Viagem{
        +int ViagemId
        +int DestinoId
        +DateTime DataPartida
        +DateTime DataRetorno
        +string Status
        +Cliente Cliente
        +Destino Destino
    }

    class AppDbContext {
        +DbSet<Cliente> Clientes
        +DbSet<Destino> Destino
        +DbSet<Viagem> Viagem
        +DbSet<Reserva> Reservas
        +OnModelCreating(ModelBuilder)
        +OnConfiguring(DbContextOptionsBuilder)
    }
```


### REPOSITORY LAYER

```mermaid
classDiagram
IGenericRepository <|-- GenericRepository
IClienteRepository <|-- ClienteRepository
GenericRepository <|-- ClienteRepository
AppDbContext <-- GenericRepository
AppDbContext <-- ClienteRepository

class IGenericRepository {
  <<interface>>
  + GetAllAsync(Func<IQueryable<T>, IQueryable<T>>) Task<IEnumerable<T>>
  + GetByIdAsync(int, Func<IQueryable<T>, IQueryable<T>>) Task<T?>
  + AddAsync(T) Task
  + UpdateAsync(T) Task
  + DeleteAsync(int) Task
}

class IClienteRepository {
  <<interface>>
  + GetAllWithReservasAsync() Task<IEnumerable<Cliente>>
  + GetByIdWithReservasAsync(int) Task<Cliente>
}

class GenericRepository {
  - AppDbContext _context
  - DbSet<T> _dbSet
  + GetAllAsync(Func<IQueryable<T>, IQueryable<T>>) Task<IEnumerable<T>>
  + GetByIdAsync(int, Func<IQueryable<T>, IQueryable<T>>) Task<T?>
  + AddAsync(T) Task
  + UpdateAsync(T) Task
  + DeleteAsync(int) Task
}

class ClienteRepository {
  - AppDbContext _context
  + GetAllWithReservasAsync() Task<IEnumerable<Cliente>>
  + GetByIdWithReservasAsync(int) Task<Cliente>
}
```

## Diagrama de caso de uso

![casoDeuUso](https://github.com/user-attachments/assets/53c82fdb-9ed0-4c76-85b6-9d09aa1be0da)

---
