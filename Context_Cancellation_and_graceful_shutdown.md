# Context Cancellation and graceful shutdown

https://github.com/sat-h/go-queue/blob/673e79ecbc6e51178b49b807107e7197bb5fa3e4/internal/worker/worker.go#L35
```go
func (w *Worker) poll(ctx context.Context, jobs chan<- job.Job) {
	for {
		select {
		case <-ctx.Done():
			return
		default:
			result, err := w.Queue.Dequeue(ctx)
			if err == redis.Nil {
				time.Sleep(time.Second)
				continue
			}
			if err != nil {
				log.Printf("Error dequeuing: %v", err)
				continue
			}

			var j job.Job
			if err := json.Unmarshal([]byte(result), &j); err != nil {
				log.Printf("Invalid job: %v", err)
				continue
			}

			jobs <- j
		}
	}
}
```

## :question: Q1. What is case <-ctx.Done() doing?

### :bulb: A. It's reading the channel (let's call it done channel) returned by ctx.Done()

## :question: Q2. Where is a done channel created?

### :bulb: A. A context is created in the worker/main.go. 

```go
ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
```
Under the hood signal.NotifyContext calls context.WithCancel(parentCtx). This is when the done channel is created inside a cancelCtx.

## :question: Q3. What's going on here ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)

### :bulb: A.

signal.NotifyContext(...)
This function:

* Creates a cancelable context (using context.WithCancel under the hood)
* Starts listening for specific OS signals (SIGINT, SIGTERM)
* When one of those signals is received:
      - It automatically cancels the context
      - That means: ctx.Done() will be closed

## :question: Q4. 
:question: 