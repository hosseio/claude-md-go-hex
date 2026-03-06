# Go + CQRS + Hexagonal Patterns

## Folder Structure

```
internal/
└── {aggregate}/
    ├── {entity}.go
    ├── {value_objects}.go
    ├── repository.go
    ├── view.go
    ├── creator/create_{entity}_command.go
    ├── canceller/cancel_{entity}_command.go
    ├── {action}er/{action}_{entity}_command.go
    ├── reader/{entity}_query_service.go
    ├── grpc/{entity}_server.go
    ├── http/server.go
    ├── mongo/{entity}_repository.go
    ├── kafka/{event}_handler.go
    └── bootstrap/
        ├── config.go
        ├── providers.go
        └── service.go
```

## 1. Domain Entity

```go
package order

type Order struct {
    aggregate.BaseAggregate
    id     ID
    status Status
}

func New(id ID) Order {
    o := Order{id: id, status: Created}
    o.Record(event.OrderCreated{ID: string(id)})
    return o
}

func (o *Order) Cancel() error {
    if err := o.status.changeTo(Cancelled); err != nil {
        return err
    }
    o.status = Cancelled
    o.Record(event.OrderCancelled{ID: string(o.id)})
    return nil
}
```

## 2. Entity Validation

```go
package order

var (
    ErrOrderIDBlank    = errors.New("order id cannot be blank")
    ErrOrderAmountZero = errors.New("order amount must be greater than zero")
)

type NewOrderRequest struct {
    ID        string
    Amount    float64
    CreatedAt time.Time
    UpdatedAt time.Time
}

func NewOrder(req NewOrderRequest) (*Order, error) {
    o := &Order{
        id:        req.ID,
        amount:    req.Amount,
        createdAt: req.CreatedAt,
        updatedAt: req.UpdatedAt,
    }
    return o, o.validate()
}

func (o *Order) validate() error {
    if o.id == "" {
        return ErrOrderIDBlank
    }
    if o.amount <= 0 {
        return ErrOrderAmountZero
    }
    return nil
}
```

Key rules:
- Errors as package-level `var` with `Err` prefix
- Never use `time.Now()` in constructors — timestamps come from caller
- Return `entity, entity.validate()` — entity returned even on error
- Tests use `errors.Is()`

## 3. Command Handler

```go
package creator

type CreateOrderCommand struct {
    ID string
}

type CreateOrderCommandHandler struct {
    repository order.Repository
    dispatcher aggregate.EventDispatcher
}

func (h CreateOrderCommandHandler) Handle(ctx context.Context, cmd CreateOrderCommand) error {
    id, err := order.NewID(cmd.ID)
    if err != nil {
        return fmt.Errorf("cannot handle create order command. id error: %w", err)
    }
    o := order.New(id)
    if err = h.repository.Save(ctx, o); err != nil {
        return fmt.Errorf("cannot handle create order command. repository error: %w", err)
    }
    h.dispatcher.Dispatch(ctx, o.GetEvents())
    return nil
}
```

## 4. Repository Interface

```go
package order

type Repository interface {
    ByID(ctx context.Context, id string) (Order, error)
    Save(ctx context.Context, order Order) error
}
```

## 5. Value Object with State Machine

```go
package order

type Status int

const (
    Created Status = iota
    Processing
    Completed
    Cancelled
    Returned
)

var validTransitions = map[Status][]Status{
    Created:    {Processing, Cancelled, Completed},
    Processing: {Cancelled, Completed},
    Completed:  {Returned},
    Cancelled:  {Returned},
    Returned:   {},
}

func (s *Status) changeTo(newStatus Status) error {
    statuses, ok := validTransitions[*s]
    if !ok {
        return StatusNotValid
    }
    for _, status := range statuses {
        if status == newStatus {
            return nil
        }
    }
    return TransitionNotValid
}
```

## 6. Bootstrap / DI

```go
package bootstrap

func NewService(ctx context.Context, cfg Config) (*Service, error) {
    db, err := mongo.NewClient(cfg.MongoDB.URI)
    if err != nil {
        return nil, err
    }
    orderRepo := mongo.NewOrderRepository(db)
    createHandler := creator.NewCreateOrderCommandHandler(orderRepo, eventDispatcher)
    grpcServer := grpc.NewOrderServer(createHandler, cancelHandler)
    return &Service{grpcServer: grpcServer}, nil
}
```
